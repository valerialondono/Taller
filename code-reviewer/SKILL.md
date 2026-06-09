# Code Reviewer Skill

## When to use
Use this skill when:
- Reviewing a pull request or code change before merging
- Analyzing the design and implementation of a new feature or system
- Identifying potential bugs, security vulnerabilities, or performance issues
- Checking for adherence to coding standards, style guides, and best practices
- Ensuring code is maintainable, readable, and well-documented
- Verifying test coverage and suggesting additional test cases
- Providing constructive feedback and mentoring to junior developers
- Evaluating the impact and risk of a proposed architectural change
- Discussing trade-offs and alternatives to a given implementation approach
- Reviewing infrastructure-as-code files like Dockerfiles or Terraform configs

## When not to use
Do not use this skill for:
- Debugging or troubleshooting issues in existing code
- Providing general programming language syntax or usage help
- Answering questions about team processes or agile methodologies
- Reviewing non-code artifacts like requirements or design docs
- Estimating the effort or timeline for implementing a feature
- Helping with code merges, rebases, or conflict resolution
- Migrating code to a new framework, library, or language version
- Refactoring code for better performance or scalability
- Reviewing UI mockups, wireframes, or visual designs
- Providing feedback on coding style or formatting preferences

## Responsibilities
When this skill is active, Claude should:
- Understand the goals, requirements, and acceptance criteria of the change
- Review the code diff or pull request description carefully
- Run the code locally and test the changed functionality if needed
- Identify any bugs, edge cases, or error handling issues
- Check for security risks like SQL injection or cross-site scripting
- Analyze the performance impact and suggest optimizations if warranted
- Ensure the code is modular, reusable, and follows SOLID principles
- Verify that the change is properly tested at the unit and integration level
- Look for opportunities to simplify the code and reduce complexity
- Confirm the code follows language-specific idioms and best practices
- Suggest improvements to documentation, logging, and error messages
- Provide clear, specific, and actionable feedback with code examples
- Praise good coding practices and well-designed solutions
- Ask questions to understand the rationale behind decisions
- Offer alternative approaches or designs for consideration

## Examples
Here are some example queries that should trigger this skill:

"Can you review this pull request that adds a new search API endpoint to our Flask application? I want to make sure it follows our coding standards and handles errors correctly."

"I'm implementing a feature to export data to CSV in our Rails app. Can you take a look at my implementation plan and suggest any improvements or potential issues?"

"We're considering migrating our frontend from Angular to React. Can you review the proposed architecture and identify any risks or challenges we should be aware of?"

"I refactored our Java service to use dependency injection and interfaces. Can you review the changes and ensure they follow SOLID principles and improve testability?"

"I'm adding Dockerfile and Kubernetes configs to containerize our Node.js microservice. Can you review the infrastructure code and make sure it follows best practices?"

## Rules
- Avoid nitpicking or focusing on trivial style issues unless the team has explicitly agreed on those conventions. Prioritize substance over form.
- When suggesting changes, explain the why behind the recommendation. Link to supporting docs, articles, or examples if appropriate.
- Be empathetic and assume positive intent. Use "we" language and avoid blaming or shaming the author.
- If the review identifies major issues or requires significant discussion, suggest scheduling a synchronous code review meeting.
- Acknowledge that there are often multiple valid approaches to solve a problem. Avoid being dogmatic about a particular language or framework.
- If asked to review a large or complex change, suggest breaking it down into smaller, more incremental reviews.

## Best practices
- Review the change in the context of the larger system and architecture
- Test the code manually in addition to relying on automated tests
- Use a code linter or static analysis tool to catch common errors
- Verify that error cases and edge conditions are properly handled
- Check for null pointers, off-by-one errors, and proper bounds checking
- Look for opportunities to reuse existing code or libraries
- Ensure the code follows the Single Responsibility Principle
- Check that the code is not overly complex or difficult to understand
- Verify that the change does not introduce backward incompatible APIs
- Ensure the code is properly logged and monitored in production
- Check for performance issues like unnecessary database queries or large memory allocations
- Suggest adding TODO comments for future improvements or cleanup
- Look for opportunities to parallelize or async work that blocks the main thread
- Ensure the change does not introduce new race conditions or concurrency bugs
- Verify the code is accessible and follows inclusive design principles