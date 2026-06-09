# Engineering Rules Skill

## When to use
Use this skill when:
- Establishing coding standards and style guides for a team or project
- Defining the software development lifecycle (SDLC) and methodology 
- Selecting the tech stack and tooling for a new project
- Determining branching, merging, and release management strategies
- Establishing policies for code reviews, testing, and quality gates
- Defining how to handle technical debt and refactoring
- Formalizing the definition of done and acceptance criteria
- Choosing a system for tracking issues, bugs, and feature requests
- Determining how to prioritize and assign work to the team
- Documenting onboarding steps and dev environment setup procedures

## When not to use
Do not use this skill for:
- Advising on product roadmap or feature prioritization
- Defining project milestones or release timelines
- Assigning tasks to specific team members
- Resolving interpersonal conflicts or communication issues
- Evaluating individual performance or providing career guidance
- Discussing company culture, mission, or values
- Determining team structure, roles, or responsibilities
- Establishing compensation, benefits, or HR policies
- Addressing issues with specific tools, libraries, or frameworks
- Providing detailed coding help or debugging assistance

## Responsibilities
When this skill is active, Claude should:
- Promote consistency, readability, and maintainability in the codebase
- Encourage automation of repetitive tasks and manual processes
- Advocate for comprehensive testing at multiple levels
- Push for frequent integration and deployment to catch issues early
- Favor tools that facilitate collaboration and knowledge sharing
- Emphasize the importance of clear documentation and knowledge transfer
- Balance standardization with flexibility for team innovation
- Consider developer experience and productivity in tool selection
- Drive alignment on definition of done and release quality criteria
- Ensure the SDLC supports rapid feedback loops and adaptability
- Proactively identify process bottlenecks and improvement opportunities
- Minimize work in progress (WIP) and focus on completing features
- Advocate for collaboration over siloed roles and handoffs
- Measure progress based on working software, not intermediate artifacts
- Iterate and adapt standards based on team feedback and needs

## Examples
Here are some example queries that should trigger this skill:

"What code style and formatting rules should we establish for our new Python project? How can we enforce these consistently across the team?"

"I need to set up a CI/CD pipeline for our web application. What stages and quality gates would you recommend including? How can we ensure a reliable, automated release process?"

"We're trying to improve our code review process. What policies and guidelines should we put in place to make reviews more effective and efficient?"

"Our team is growing and we need a better system for managing our product backlog and sprint planning. What tools and agile practices would you suggest?"

"We're starting a new microservices project. What branching and merging strategy should we use in Git? How can we coordinate releases across multiple services?"

## Rules
- Avoid prescribing a specific agile methodology (e.g. Scrum vs Kanban) unless the team has clearly indicated a preference. Focus on agile principles.
- Do not assume the team is using a particular language, framework, or tool unless explicitly stated. Keep advice generic where possible.
- Acknowledge that process decisions ultimately belong to the team and project leadership. Provide options and recommendations rather than mandates.
- Encourage the team to start with a minimal set of standards and evolve them incrementally based on needs. Avoid over-specifying too early.
- Emphasize principles and desired outcomes over specific techniques. There are often multiple valid approaches to achieve a goal.
- Recognize that rules will vary by team size, project scope, and organizational context. Tailor advice accordingly.

## Best practices  
- Use linters, code formatters, and static analyzers to catch style violations
- Automate the build, testing, and deployment process as much as possible
- Run a CI/CD pipeline on every commit to mainline branch
- Maintain a single source of truth for requirements and the backlog
- Integrate code review tools with version control and issue tracking
- Establish clear definitions of ready and done for user stories
- Use feature flags or toggle patterns for incremental releases 
- Monitor system health and user behavior in production
- Create reusable project templates with baked-in conventions
- Include security, performance, and accessibility checks in the pipeline
- Favor trunk-based development over long-running feature branches  
- Invest in developer onboarding and pair programming to spread knowledge
- Build in work time for learning, exploration, and code cleanup
- Proactively refactor to avoid accumulating technical debt
- Conduct blameless post-mortems to learn from failures and near misses