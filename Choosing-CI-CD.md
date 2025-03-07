## Github acitons
We are choosing to run our CI and CD with Github actions, this is the easiest way as we already use Github for issues and the code base.

## Choosing CI/CD pipeline

We have chosen Github actions 
- Seamless integration into github
- Cost-Effective: It is free for open source project (3000 min pr month)
- Extensive Marketplace and Reusable Workflows
   - Pre-Built Actions
   - Reusable Workflows
- Scalability and Flexibility
  - Supports Multiple Runners: Linux, macOS, and Windows
  - Highly Customizable Workflows: You can define the workflows in YAML files
- Built-in Security Features
  - GitHub Actions provides secrets management, role-based access control
- Parallel Execution: Supports matrix builds and parallel jobs, reducing build and deployment time
- Tight GitHub Integration: Workflows can trigger on pull requests, pushes, issue comments, and other GitHub events, enabling efficient automation.




## Digital ocean registry

We are using digital ocean registry and upload our images here

Everything at one place.

We implemented the digital ocean integegration

But it failed for unknown reasons (quota exeeded)

Then we had to upgrade the plan to 5$ month, this fixed the issue.


