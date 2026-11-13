# Stateless vs Stateful Security List in OCI

In Oracle Cloud Infrastructure (OCI), Stateful and Stateless are two types of security rules that control how network traffic is allowed between instances.

1. Stateful Security Rule

A Stateful rule automatically allows response traffic for an already established connection.

We do not need to create a separate rule to allow response traffic.

It is the default option for security rules in OCI.

Example: If we allow ICMP traffic (Ping) through an ingress rule, the instance can automatically send a reply without requiring a separate egress rule for the response.

2. Stateless Security Rule

A Stateless rule does not automatically allow response traffic.

We need to create separate ingress and egress rules to allow traffic in both directions.

Both directions of communication must be configured manually.

Example: If we allow ICMP traffic through an ingress rule, we also need to create an appropriate egress rule to allow the ICMP reply. Otherwise, the Ping request may not receive a response.

## Difference Between Stateful and Stateless

<img width="643" height="263" alt="image" src="https://github.com/user-attachments/assets/3b1d805f-6259-4f26-a66f-f3b69927813e" />

### Conclusion

Stateful: Allows incoming traffic and automatically permits its response traffic.

Stateless: Allows only the traffic defined in the rule, so separate rules are required for response traffic.

Note: Stateful and Stateless settings are available for both Ingress and Egress rules in OCI Security Lists.
