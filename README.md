# Awesome Node Job Processing

A curated list of Node.js libraries for job processing, task scheduling, cron jobs, and background workers

## Overview

Node.js applications often need reliable background job processing, especially as projects scale beyond simple request-response patterns. Whether you're building APIs, microservices, or full-stack applications with frameworks like Next.js, job queues and task schedulers become essential infrastructure.

Coming from frameworks like Rails or Django, you might find yourself searching for the equivalent of Sidekiq, Celery, or Active Job. This list covers production-ready solutions for:

- **Background job processing** - Handle long-running tasks asynchronously without blocking requests
- **Task scheduling** - Run jobs on schedules using cron syntax or intervals  
- **Workflow orchestration** - Coordinate complex multi-step processes with retries and error handling
- **AI/LLM workloads** - Process AI inference, embeddings, and agent workflows that require durable execution
- **Distributed systems** - Scale job processing across multiple servers and workers

All libraries include GitHub star counts and maintenance status to help you choose battle-tested solutions.

## Contents

- [Libraries](#libraries)
- [Contributing](#contributing)
- [License](#license)

## Libraries
<table>
<tr>
<td width="100%">

### [RabbitMQ](https://github.com/rabbitmq/rabbitmq-server)
![Stars](https://img.shields.io/github/stars/rabbitmq/rabbitmq-server?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/rabbitmq/rabbitmq-server?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Open-source message broker supporting multiple messaging protocols. Reliable distributed job queuing with acknowledgments, retries, and dead-letter queues. For Node.js, use [amqplib](https://github.com/amqp-node/amqplib) client.

</td>
</tr>
<tr>
<td width="100%">

### [Temporal](https://github.com/temporalio/temporal)
![Stars](https://img.shields.io/github/stars/temporalio/temporal?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/temporalio/temporal?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Open-source microservices orchestration platform for writing durable workflows and long-running processes. Built-in retries, timeouts, and failure handling. For Node.js, use the [TypeScript SDK](https://github.com/temporalio/sdk-typescript).

</td>
</tr>
<tr>
<td width="100%">

### [Convex](https://github.com/get-convex/convex-backend)
![Stars](https://img.shields.io/github/stars/get-convex/convex-backend?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/get-convex/convex-backend?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Open-source backend platform with built-in scheduled functions and cron jobs. Provides real-time database with TypeScript support, automatic job scheduling, and local-first development. Self-hostable to prevent vendor lock-in.

</td>
</tr>
<tr>
<td width="100%">

### [Trigger.dev](https://github.com/triggerdotdev/trigger.dev)
![Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/triggerdotdev/trigger.dev?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Open-source background job framework for TypeScript. Long-running jobs, scheduled tasks, and webhooks with a beautiful developer experience. Self-hostable with built-in dashboard.

</td>
</tr>
<tr>
<td width="100%">

### [Faktory](https://github.com/contribsys/faktory)
![Stars](https://img.shields.io/github/stars/contribsys/faktory?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/contribsys/faktory?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Language-agnostic persistent background job server from the makers of Sidekiq. Simple, fast job processing with multiple language support including Go, Ruby, Python, and more. For Node.js, use [faktory_worker_node](https://github.com/jbielick/faktory_worker_node).

</td>
</tr>
<tr>
<td width="100%">

### [BullMQ](https://github.com/taskforcesh/bullmq)
![Stars](https://img.shields.io/github/stars/taskforcesh/bullmq?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/taskforcesh/bullmq?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Premium Queue package for handling distributed jobs and messages in Node.js. Built on top of Redis with a focus on performance, stability, and robustness.

</td>
</tr>
<tr>
<td width="100%">

### [Inngest](https://github.com/inngest/inngest)
![Stars](https://img.shields.io/github/stars/inngest/inngest?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/inngest/inngest?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Durable workflow engine for TypeScript and JavaScript. Event-driven background jobs with scheduling, retries, and built-in observability. Works with serverless functions and supports self-hosting.

</td>
</tr>
<tr>
<td width="100%">

### [cron](https://github.com/kelektiv/node-cron)
![Stars](https://img.shields.io/github/stars/kelektiv/node-cron?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/kelektiv/node-cron?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Cron for Node.js. Parse cron expressions, calculate next execution, and iterate over dates.

</td>
</tr>
<tr>
<td width="100%">

### [node-cron](https://github.com/node-cron/node-cron)
![Stars](https://img.shields.io/github/stars/node-cron/node-cron?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/node-cron/node-cron?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

A simple cron-like job scheduler for Node.js. Schedule tasks using cron syntax without external dependencies.

</td>
</tr>
<tr>
<td width="100%">

### [pg-boss](https://github.com/timgit/pg-boss)
![Stars](https://img.shields.io/github/stars/timgit/pg-boss?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/timgit/pg-boss?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

PostgreSQL-based job queue for Node.js. Provides job scheduling, retries, and rate limiting using only PostgreSQL.

</td>
</tr>
<tr>
<td width="100%">

### [graphile-worker](https://github.com/graphile/worker)
![Stars](https://img.shields.io/github/stars/graphile/worker?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/graphile/worker?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

High performance PostgreSQL-based job queue for Node.js. Optimized for high throughput and low latency.

</td>
</tr>
<tr>
<td width="100%">

### [Vercel Workflow DevKit](https://github.com/vercel/workflow)
![Stars](https://img.shields.io/github/stars/vercel/workflow?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/vercel/workflow?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Open-source Workflow Development Kit for building durable, resilient, and observable workflows in JavaScript. Easily add durability and state management to async operations. Build apps and AI agents that can suspend and resume execution.

</td>
</tr>
<tr>
<td width="100%">

### [Sidequest.js](https://github.com/sidequestjs/sidequest)
![Stars](https://img.shields.io/github/stars/sidequestjs/sidequest?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/sidequestjs/sidequest?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-✅-success?style=flat-square)

Durable, distributed, and cloud-agnostic queue for Node.js. Supports multiple backends (PostgreSQL, MySQL, SQLite, MongoDB) with modern management UI. Run queues anywhere without vendor lock-in.

</td>
</tr>
<tr>
<td width="100%">

### [Primitive](https://github.com/primitivesystemsdev/typescript-sdk)
![Stars](https://img.shields.io/github/stars/primitivesystemsdev/typescript-sdk?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/primitivesystemsdev/typescript-sdk?style=flat-square)
![Self-Hostable](https://img.shields.io/badge/Self--Hostable-❌-red?style=flat-square)

TypeScript SDK for running background jobs on a hosted service from Node.js. Save a request key before submitting a job to recover its run ID after a lost response.

</td>
</tr>
</table>

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to add new libraries to this list.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

