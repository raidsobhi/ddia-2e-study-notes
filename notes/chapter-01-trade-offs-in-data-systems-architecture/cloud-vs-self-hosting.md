# Who is responsible for operating each part of the system?

## The Real Decision

Choosing between cloud services and self-hosting is not simply choosing where servers are located. The more useful question is:

**Who is responsible for operating each part of the system?**

A team can rent virtual machines from a cloud provider and still self-host its database, cache, and application. Conversely, a team can run its application on its own virtual machines while relying on managed database and object-storage services.

The distinction is the operational responsibility transferred to a provider.

## What Self-Hosting Means

With self-hosting, the team operates the software and infrastructure components itself.

For example, a team might rent a VPS and install:

- The application API
- PostgreSQL
- Redis
- Background workers
- MinIO for object storage

The team is responsible for tasks such as:

- Provisioning and configuring servers
- Installing and upgrading software
- Database backups and restore testing
- Monitoring, alerting, and incident response
- Security patches and access control
- Replication, failover, and recovery
- Capacity planning and scaling

A rented VPS is still self-hosting when the team manages the services running on it.

## What Managed Cloud Services Mean

With a managed service, the provider operates more of the underlying service.

For example:

| Self-hosted component | Managed alternative |
|---|---|
| PostgreSQL installed on a VPS | Amazon RDS for PostgreSQL |
| Redis installed on a VPS | Amazon ElastiCache |
| MinIO operated by the team | Amazon S3 |
| Self-managed application instances | A managed container or compute platform |

Managed services can reduce the amount of infrastructure work the team performs, but they do not remove all operational responsibility.

The team still needs to understand:

- Data modeling and query performance
- Backups and recovery requirements
- Availability and failure modes
- Security and permissions
- Service limits and configuration
- Cost monitoring and capacity planning
- Application-level observability

A managed database does not automatically make a poorly designed query fast or an application highly available.

## Comparing the Trade-Offs

| Dimension | Self-hosting | Managed cloud service |
|---|---|---|
| Operational work | Mostly handled by the team | More handled by the provider |
| Control | More control over configuration and environment | Control is limited to supported options |
| Customization | Often greater flexibility | Depends on the service |
| Expertise | Requires operational knowledge | Can reduce the expertise needed for routine operations |
| Maintenance | Team handles upgrades, patches, and recovery procedures | Provider handles some of these responsibilities |
| Debugging | More access to OS-level metrics, logs, and configuration | Some internals may be inaccessible |
| Scaling | Team provisions and configures capacity | Some services support easier or automatic scaling |
| Cost | Can be economical for stable, well-understood workloads | Can be economical when flexibility and reduced operations work matter |

Neither option is universally cheaper or better. Compare the full cost: infrastructure, engineering time, operational expertise, reliability requirements, and the cost of downtime.

## How Workload Characteristics Affect the Choice

### Predictable Workload

Suppose an application has relatively stable traffic and resource consumption.

If the team has the skills to operate its infrastructure, self-hosting may be cost-effective. The team can provision capacity for the expected workload and tune the system for its needs.

However, the team must still plan for failures, backups, security updates, and growth.

### Variable Workload

Now imagine an e-commerce application with large traffic spikes during promotions.

Provisioning enough self-hosted capacity for the largest spike may leave expensive resources idle during normal periods. Managed or elastic cloud services can make it easier to increase capacity during peaks and reduce it afterward.

Elasticity is not free or automatic in every service. The application must support scaling, and the team must understand service limits, scaling delays, and cost implications.

## What If the Workload Changes Later?

The original infrastructure decision does not have to be permanent.

A project might begin with self-hosting because its workload is stable, then grow into a workload with unpredictable peaks.

A sensible response is to identify the bottleneck and change only what needs to change.

For example:

1. Measure CPU, memory, database latency, connection counts, queue depth, and traffic patterns.
2. Determine whether the bottleneck is the API, database, cache, workers, storage, or network.
3. Scale the affected component vertically or horizontally where appropriate.
4. Move a component to a managed service if the operational or scaling benefits justify the cost.
5. Validate the change and monitor the new architecture.

Do not migrate everything to a managed platform merely because traffic increased. A larger VPS, additional worker instances, query optimization, or a better cache strategy may solve the actual problem.

## Vertical Scaling, Horizontal Scaling, and Managed Services

These are related but different decisions.

- **Vertical scaling:** give one machine more CPU, memory, or storage.
- **Horizontal scaling:** add more instances and distribute work across them.
- **Managed services:** transfer some operational responsibilities to a provider.

A team can horizontally scale self-hosted API servers. It can also use a managed database while running its application on self-managed virtual machines.

Scaling strategy and hosting responsibility should not be treated as the same axis.

## A Hybrid Architecture

A system does not need to be entirely self-hosted or entirely managed.

For example:

| Component | Possible deployment |
|---|---|
| API | Self-managed virtual machines or containers |
| Background workers | Separate self-managed instances |
| PostgreSQL | Managed database |
| Redis | Self-hosted or managed cache |
| Object storage | Managed object storage |

This can be a practical transition path: move the components whose operational burden or availability requirements justify a managed service, while keeping other components where they are.

A hybrid architecture also introduces network dependencies, service-specific security configuration, and potentially more complex troubleshooting. Those costs should be considered.

## Designing for Change

To make future infrastructure changes easier:

- Keep the API as stateless as practical.
- Separate background workers from API processes.
- Avoid storing durable application data only on an application server's local disk.
- Use clear interfaces between application components.
- Keep configuration outside the application image.
- Automate infrastructure and deployment configuration where practical.
- Test backups and recovery procedures.
- Document dependencies, data flows, and operational ownership.

These practices reduce coupling between the application and a particular deployment environment. They do not make migration effortless, but they make it more manageable.

## A Practical Decision Framework

Before choosing, ask:

1. Is the workload predictable or highly variable?
2. Does the team have the expertise and time to operate the services?
3. How much downtime can the business tolerate?
4. How much control and customization does the workload require?
5. What is the total cost, including engineering and operational effort?
6. What availability, backup, and recovery objectives must be met?
7. Can the architecture evolve without a full rewrite?

Choose based on the workload, team capabilities, and business requirements, not on the assumption that cloud is always cheaper or that self-hosting is always more controllable in ways that matter.

## Mental Model

**Self-hosting** means the team carries more of the operational responsibility.

**Managed cloud services** mean the provider takes on some of that responsibility in exchange for service constraints, provider dependency, and a different cost model.

The important architectural question is not just where the system runs, but which responsibilities the team wants and is equipped to own.
