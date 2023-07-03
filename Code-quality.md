# General

Code quality is important for a number of reasons.

First and foremost, high-quality code is more likely to be bug-free. This means that code will be more reliable and it will save time and money in the long run.

In addition, code that is easy to read and understand is easier to maintain. This is because you will be able to quickly identify where problems are and how to fix them, [helping you to code faster](https://anyinstructor.com/how-to-code-faster/).

Finally, high-quality code is more likely to be reused by other developers, which can save your team a lot of time and effort in the future.

Whether you're working in a team or doing [freelance coding on the side](https://anyinstructor.com/how-to-make-money-coding/), writing high-quality code is essential to becoming an overall better programmer.


This all is even more critical when it comes to Qilin.Cloud as a [technology platform](https://github.com/QilinCloud/QilinCloud/wiki/Technology-Platform) where developers like you build its products on it. Therefore, we use a variety of different techniques to ensure a high code quality for you.

We share this information with you, not only to build trust on our technology platform, but also to help you create the best possible product.

# Be open

Fron our point of view, [open commerce](https://github.com/QilinCloud/QilinCloud/wiki/Open-Commerce) is the future of e-commerce. 

🗣️ "Rome wasn’t built in a day, and neither are ecommerce experiences. Much like city planning, crafting efficient, meaningful customer journeys involve a chain of decisions across numerous disciplines and an ecosystem of vendors. Early choices have an outsize effect on the experience you deliver to your customers." - _Ben Marks, Director shopware AG_

Ultimately the capacity to shape and grow these experiences over time comes back to one of the earliest choices: your technology platform. When it comes to choosing a platform to help you create and convert opportunities while minimizing opportunity cost, open commerce platforms like Qilin.Cloud provide clear advantages over closed platforms.

## Closed vs. open platforms

Closed platforms offer a “black box” core in which integrations and limited customization are possible through rigid configuration and predefined extension points. Black box commerce platforms are numerous and varied in their approach: Shopify, commercetools, Spryker and Salesforce Commerce Cloud are examples serving different markets and requirements. This approach isn’t inherently bad, but it is limiting. 

Open platforms like Qilin.Cloud are based on open source code and its inherently collaborative culture which allows developers like you to build the exact experience their customers and teams need – without limitation. Everything – literally everything – is open for customization, extension, and integration. This is significant to developers who must differentiate themselves from their competitors, deliver insightful & authentic experiences for their customers, and innovate their way to be future-proof.

## Open commerce advantages

Qilin.Cloud and other open commerce technology platforms are among the largest in the business – and there is tremendous strength in numbers. The number of participants and the [open exchange](https://github.com/QilinCloud/QilinCloud/discussions) of code, ideas, and feedback allows open platforms to rapidly prioritize, develop, and deliver core features which meet today’s customer expectation – and to set new expectations for tomorrow in a virtuous cycle of innovation.

## Speed of innovation 

Closed platforms may allow for speedy local customization, but new core features are only gradually released according to the demands of the bulk of their users. Open platforms allow developers and their teams to engage the endless variety of requirements in this business head-on. Open source and the free exchange of ideas allows for rapid prototyping of cutting-edge features, driving the next generation of unique customer experiences. This real-world laboratory allows open commerce vendors like Qilin.Cloud to remain at the forefront of “what comes next” – while ensuring robustness of the core.

## Security and quality in the open

Closed platforms claim security through obscurity: the application is safe in part because the core code is not available. Open source takes a completely difference stance: because the core is built in the open, there are countless eyes on it, and both issues and exploits are much more likely to be identified and resolved. The ongoing success of [bug bounty programs](https://github.com/QilinCloud/QilinCloud/security) is a testament to this approach. Developers should feel assured by the robust security and quality of open source code and by the freedom it grants should they ever choose to move providers or even to switch platforms if need be.

## Avoiding lock-in

Regardless of the choice to use a closed or open platform, sometimes change is necessary. Open commerce ecosystems can be a safe bet in this case, especially when developer education is freely available, and the stack is easy to learn – as is the case with Qilin.Cloud. And in the rare occasion when a user outgrows a platform, the data remains under the merchant’s control, facilitating migration.

## Total cost of ownership

TCO is perhaps the most misunderstood and abused metric across the commerce landscape – it’s magical how every platform manages to have the best/lowest TCO, right? However, the purported TCO advantages of black box systems are offset by two categories of cost: the literal cost of licensing, transaction, and extension fees, and the insidious opportunity cost of not being able to deliver or to drive exactly what your customers need due to the limitation of closed platforms.

# Use a Linter

The use of linter will help you to avoid many problems. As we all know, linters reads the codes and gives errors and warnings if the code is not compliant with the language’s specific standard defined. We recommend to use it directly in your IDE.

Popular IDEs such as VS Code, JetBrains, Atom has numerous integrations and add-ons for code lint. For example, VS Code has [linting for Python](https://code.visualstudio.com/docs/python/linting), [JS lint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), and other popular programming languages.

🗣️ _When adding Linting for an existing code base, I would recommend starting with a minimal ruleset. Then you can add more rules gradually based on manual code review findings._

Integrate Linter tools with the CI process help teams to enforce code quality and establish governance. We can do it with CI/CD tools such as Jenkins, Azure DevOps, Bamboo, etc. Few examples for automated linter are [flake8](https://flake8.pycqa.org/en/latest/), [black](https://github.com/psf/black), [pre-commit](https://pre-commit.com/).

Some of the code quality evaluation platforms like [SonarCloud](#quality-gates) also provide the linter to run at the IDE level, imposing the same rule set defined for the platform in one place.

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/4fe9fa5b-1424-42e6-9b15-c97db0f37a20)

Also, there are practices where you can enforce the development team to check linting before committing the code, reducing the overall iteration time. You can do that for example by adding the linter execution at git pre-commit hooks.

# Define Coding Standards
# Right Balance of Comments
# Highly-Supported Libraries
# Test Automation
# Manual Code Review
# Quality Gates
# Vulnerability Scanning

