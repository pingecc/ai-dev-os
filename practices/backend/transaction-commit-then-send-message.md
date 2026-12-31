# 事务提交成功后再发送消息

> 数据库事务写入业务数据后，消息应在提交成功后再发送；`AFTER_COMMIT` 只解决发送时机，不能接受消息丢失时需使用 Transactional Outbox 或事务消息。

- 状态：草稿
- 最后更新：2026-12-31
- 关键词：事务、消息、最终一致性、Transactional Outbox、Spring

## 适用场景

- 适用于：在数据库事务中写业务数据，并需要通知消息队列或事件总线，例如订单创建、状态变更后触发下游处理。
- 不适用于：消息与本次事务结果无关；或业务不能接受消息丢失，却没有引入 Outbox、事务消息或其他持久化补偿机制。

## 常见问题

| 现象 | 原因 | 影响 |
| --- | --- | --- |
| 事务回滚后消息已发出，或下游回查不到数据 | 消息早于事务提交（先发后提交，或在事务内直接发送） | 下游处理不存在的数据，或按“数据不存在”静默失败 |
| 消息系统故障导致主业务失败 | 在事务内直接发送消息，把外部调用和本地事务绑定 | 本地事务回滚，故障范围扩大 |
| 事务已提交但消息丢失 | 提交后发送前进程崩溃或重启 | 下游漏处理，需要补偿或对账 |
| 数据已提交但接口返回失败 | 提交后回调抛异常，但事务无法回滚 | 调用方误以为失败并重试，可能产生重复副作用 |

## 推荐做法

1. **消息发送放在事务提交之后。** 业务方法只写库并发布事件或注册提交后回调，不在事务内调用消息系统。Spring 首选 `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`，也可用 `TransactionSynchronizationManager.registerSynchronization` 的 `afterCommit`。
2. **区分“回滚不发送”和“可靠投递”。** `AFTER_COMMIT` 是进程内同步回调，事件不持久化：回滚不会发送，消息系统故障不会回滚本地事务；但提交后进程崩溃可能丢消息，发送失败也不会自动重试。
3. **按可靠性要求选择方案。** 可接受极少量丢失且有日志、告警、对账或人工补偿时，用提交后发送；不能接受丢失时，用 Transactional Outbox：在同一事务写业务数据和待发送记录，提交后由任务发送、重试并更新状态；或评估消息队列的事务消息能力。
4. **Outbox/事务消息按至少一次投递设计。** 消息携带唯一事件标识、业务标识和必要版本；消费端用唯一键、状态机或条件更新幂等，能够处理重复和乱序。
5. **明确处理提交后的失败。** 已提交后发送失败无法回滚，必须记录日志、指标并告警，提供重试、补偿或人工处理；接口要明确结果，避免调用方误以为业务未提交而重复操作。同步发送会拉长请求耗时，异步化也不能消除丢失风险。
6. **验证关键时序。** 至少覆盖：回滚不发送；提交后发送且下游能读到数据；消息系统故障不回滚主业务；Outbox 发送前崩溃可恢复；重复消息不重复生效。

## 示例

Spring 中推荐的提交后发送方式（省略依赖注入）：

```java
// 事件
public class OrderCreatedEvent {
    private final Long orderId;
    public OrderCreatedEvent(Long orderId) { this.orderId = orderId; }
    public Long getOrderId() { return orderId; }
}

// 业务方法：只写库并发布事件
@Transactional
public Long createOrder(OrderCreateDTO dto) {
    Order order = orderRepository.save(buildOrder(dto));
    eventPublisher.publishEvent(new OrderCreatedEvent(order.getId()));
    return order.getId();
}

// 事务提交成功后发送
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    messageProducer.send("order.created", event.getOrderId());
}
```

需要可靠投递时，改用 Outbox：

```text
事务内：写业务数据 + 写入 outbox(PENDING)
提交后：发送任务读取 outbox → 发送消息 → 标记 SENT；失败则退避重试并告警
消费端：按 event_id 或业务唯一键幂等处理
```

## 注意事项 / 风险

- `@TransactionalEventListener` 只处理活动事务中发布的事件，默认 `fallbackExecution=false`；无事务时监听器不会执行。`registerSynchronization` 同样要求当前有事务。
- 提交后的异常可能回传给调用方，但数据已提交；调用方重试或接口返回需按这一语义设计。
- 读副本、缓存或下游系统可能尚未同步；消费端要容忍最终一致性延迟，不能假设提交后处处立即可读。
- Outbox 需要同事务写入、重试、告警、积压监控和清理；消息队列的事务消息语义依产品而异，消费端仍需幂等。
- 消息格式变更保持向后兼容；不发送密钥、令牌或不必要的个人敏感信息。

## 相关实践

- 通用原则：[AGENTS.md](../../AGENTS.md)（事务边界、外部调用、最终一致性、幂等）。
- 关联领域：测试（时序、故障、重复消息验证）；前端（已提交但接口报错时的重试提示）；产品（能否接受消息延迟或丢失）。
- [后端模板](template.md) · [AI Dev OS 实践索引](../../index.md)
