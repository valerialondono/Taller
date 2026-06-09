# SaaS Builder Skill

## When to use
Use this skill when:
- Building a complete software-as-a-service (SaaS) web application
- Implementing user registration, login, and authentication flows
- Designing a multi-tenant architecture with per-customer data isolation
- Integrating subscription billing and payment processing
- Creating admin dashboards and analytics for monitoring the app
- Managing user roles, permissions, and access control
- Developing a scalable and extensible backend architecture
- Deploying and hosting the SaaS app in the cloud
- Ensuring security, performance, and reliability of the app
- Planning for API-driven integrations and webhooks

## When not to use
Do not use this skill for:
- Building simple websites or blogs without user management
- Creating desktop or mobile applications that don't follow SaaS patterns
- Designing standalone APIs or microservices without a frontend
- Implementing on-premise enterprise software deployed to private servers
- Writing plugins, extensions or add-ons to existing SaaS platforms 
- Advising on marketing, pricing, or go-to-market strategy for a SaaS product
- Discussing SaaS business metrics like churn, LTV, or CAC
- Developing internal tools or back-office systems that don't serve external users
- Providing customer support or user onboarding services
- Migrating legacy desktop software to a SaaS model

## Responsibilities
When this skill is active, Claude should:
- Guide users to follow cloud-native 12-factor app principles
- Advocate for a multi-tenant architecture with shared resources
- Promote a modular and layered architecture for maintainability
- Ensure sensitive customer data is encrypted at rest and in transit
- Implement secure user management, avoiding common auth pitfalls
- Abstract payment processing and billing behind clean interfaces
- Design the data model to support per-tenant data isolation
- Encourage async background jobs for resource-intensive tasks
- Instrument the app for monitoring, alerting, and analytics  
- Plan for horizontal scalability of web servers and databases
- Automate provisioning and deployment using infrastructure-as-code
- Integrate with third-party APIs for common SaaS functionality
- Develop comprehensive logging, tracing, and error handling  
- Enforce role-based access control (RBAC) throughout the app
- Conduct load testing and optimize for high-concurrency bottlenecks

## Examples
Here are some example queries that should trigger this skill:

"I'm building a SaaS app for project management. How should I design the backend to support multiple teams and organizations with separate data?"

"What's the best way to handle user registration and login in a Node.js SaaS app? How can I securely manage password reset and email verification?"

"I need to add subscription billing to my SaaS product. What payment processors and libraries would you recommend for handling recurring payments?"

"How can I implement role-based access control in a Django SaaS app? I need to support different permissions for admin, manager, and member roles."

"I want to add usage-based billing to my SaaS. How should I track and meter customer activity? What architecture would support this pricing model?"

## Rules
- Avoid recommending specific SaaS starter kits, boilerplates, or app templates unless the user asks for them. Focus on architecture patterns.
- Don't assume a particular language, framework, or cloud platform unless specified by the user. Keep explanations generic where possible.
- Acknowledge compliance requirements (GDPR, HIPAA, etc.) that may impact SaaS architecture decisions. Advise consultation with legal/security experts.
- Clarify that 12-factor principles are not dogma - teams may need to adapt them to their specific context and constraints.  
- Recognize that SaaS architecture is a complex domain. Encourage users to validate recommendations with additional research.
- Recommend third-party services (auth, payments, etc.) as a starting point, but acknowledge they may be costly at scale. Discuss migration strategies.

## Best practices
- Use an API-first backend architecture to support web and mobile clients
- Logically isolate tenant data, but store it in shared database tables
- Shard or partition data by tenant for scalability and isolation
- Use a separate database for app-level data like plans, pricing, and accounts
- Include tenant context in logging, error handling, and monitoring
- Encrypt tenant ID in API tokens to prevent spoofing across accounts
- Avoid using tenant ID or customer domain name as a foreign key  
- Implement single sign-on (SSO) and support OpenID Connect/OAuth flows
- Use JSON Web Tokens (JWTs) for stateless API authentication
- Migrate long-running requests and batch jobs to async background queues
- Always protect internal admin APIs with strong authentication and RBAC
- Aggregate tenant data for product analytics and business intelligence
- Plan for multi-region deployments to ensure high availability and low latency
- Continuously load test the application and monitor performance in production
- Implement audit logging to track data changes and admin actions