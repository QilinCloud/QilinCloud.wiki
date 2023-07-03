# Table of Contents

- [General](#general)
- [Be open](#be-open)
- [Use a Linter](#use-a-linter)
- [Define Coding Standards](#define-coding-standards)
- [Right Balance of Comments](#right-balance-of-comments)
- [Highly-Supported Libraries](#highly-supported-libraries)
- [Test Automation](#test-automation)
  * [Unit test](#unit-test)
  * [Integration test](#integration-test)
  * [End2End test](#end2end-test)
  * [Static test](#static-test)
- [Test cases](#test-cases)
  * [Positive Test Cases](#positive-test-cases)
      - [Examples of Positive Test Cases](#examples-of-positive-test-cases)
  * [Negative Test Cases](#negative-test-cases)
    + [Examples of Negative Test Cases](#examples-of-negative-test-cases)
  * [Destructive Test Cases](#destructive-test-cases)
    + [Examples of Destructive Test Cases](#examples-of-destructive-test-cases)
  * [Applying These Test Cases Styles In Software Testing](#applying-these-test-cases-styles-in-software-testing)
- [Manual Code Review](#manual-code-review)
- [Quality Gates](#quality-gates)
- [Vulnerability Scanning](#vulnerability-scanning)
- [Bug Bounty Program](#bug-bounty-program)
  * [The benefits of a bug bounty program](#the-benefits-of-a-bug-bounty-program)
  * [The challenges of a bug bounty program](#the-challenges-of-a-bug-bounty-program)
- [Penetration Testing](#penetration-testing)
  * [What is penetration testing](#what-is-penetration-testing)
  * [Types of penetration testing](#types-of-penetration-testing)
  * [Manage the risk properly](#manage-the-risk-properly)
  * [Increase business continuity](#increase-business-continuity)
  * [Protect clients, partners, and third parties](#protect-clients--partners--and-third-parties)
  * [Helps to evaluate security investment](#helps-to-evaluate-security-investment)
  * [Help protect public relationships and guard the reputation of a company](#help-protect-public-relationships-and-guard-the-reputation-of-a-company)
  * [Comply with regulation or security certification](#comply-with-regulation-or-security-certification)
  * [Helps to tests cyber-defense capability](#helps-to-tests-cyber-defense-capability)

***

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

We've created an extra wiki page for this important topic, read it here: [Open Commerce](https://github.com/QilinCloud/QilinCloud/wiki/Open-Commerce)

# Use a Linter

The use of linter will help you to avoid many problems. As we all know, linters reads the codes and gives errors and warnings if the code is not compliant with the language’s specific standard defined. We recommend to use it directly in your IDE.

Popular IDEs such as VS Code, JetBrains, Atom has numerous integrations and add-ons for code lint. For example, VS Code has [linting for Python](https://code.visualstudio.com/docs/python/linting), [JS lint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), and other popular programming languages.

🗣️ _When adding Linting for an existing code base, I would recommend starting with a minimal ruleset. Then you can add more rules gradually based on manual code review findings._

Integrate Linter tools with the CI process help teams to enforce code quality and establish governance. We can do it with CI/CD tools such as Jenkins, Azure DevOps, Bamboo, etc. Few examples for automated linter are [flake8](https://flake8.pycqa.org/en/latest/), [black](https://github.com/psf/black), [pre-commit](https://pre-commit.com/).

Some of the code quality evaluation platforms like [SonarCloud](#quality-gates) also provide the linter to run at the IDE level, imposing the same rule set defined for the platform in one place.

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/4fe9fa5b-1424-42e6-9b15-c97db0f37a20)

Also, there are practices where you can enforce the development team to check linting before committing the code, reducing the overall iteration time. You can do that for example by adding the linter execution at git pre-commit hooks.

Qilin.Cloud developers are using [ReSharper](https://www.jetbrains.com/resharper/) and [sonarlint](https://www.sonarsource.com/products/sonarlint).

# Define Coding Standards

Defining standards has a positive impact on any organization or team. So it’s the same for software development as well. Defining the coding standard helps organizations organize and sheers the software development team’s focus to meet quality goals.

Coding standards help developers and team members work on a project that follows a specific set of guidelines—advantages of Implementing Coding Standards.

- Enhanced Efficiency
- The risk of project failure is reduced.
- Minimal Complexity
- Easy to Maintain
- Cost-Efficient


Besides, it’s also essential to establish values for the team to improve quality. A good example would be the **boy scouts rule**:

🗣️ "Always leave the campground cleaner than you found it. If you find a mess on the ground, you clean it up regardless of who might have made it" — _Robert C. Martin, The Boy Scout Rule, Chapter 8_

This is an excellent analogy to tell your team to ensure that they don’t leave half-done code.

An good example of how Qilin.Cloud is defining internal coding standards is by the using of the [SOLID principle](https://en.wikipedia.org/wiki/SOLID).

# Right Balance of Comments

🗣️ _We can identify two types of developers, who comment on everything and don’t comment on anything._

As many of us experienced, adding too many comments to the code makes it more cluttered and hard to read. On the other hand, not commenting anything leaves future developers in a state of turmoil.

Therefore, we typically recommend making the code itself self-explanatory to require minimal comments to explain it to best practices.
We would also recommend explaining what the code does instead of explaining what’s defined in the code.

However, adding comments is of no use unless they are updated while modifying the code relates to it.

# Highly-Supported Libraries

When it comes to using libraries for your code, it's important to choose ones that are well-supported. Well-supported libraries are those that are actively maintained by the development community.

This means that if you run into any problems with the library, there is a good chance that someone has already fixed it. If you happen to discover something that breaks your code, your solution is sure to be somewhere within the community.

In addition, well-supported libraries tend to have better documentation, which can save you time when you're trying to figure out how to use them.

Finally, using a well-supported library can give you peace of mind knowing that your code is compatible with the latest version of the library.

A good example of Qilin.Cloud using highly-supported libraries is the use of [redis](https://redis.io/).

# Test Automation

Testing code is essential for writing quality code. Automating the testing will help to reduce the manual overheads of repetitive testing. However, this doesn’t mean that we can eliminate manual testing.

Having a comprehensive test suit helps identify code failures and gives us the freedom to refactor with confidence.

🗣️ _It’s also important to write testable code._

*So you might wonder, where should we start? What tests should we focus on?*

Have a look at the test pyramid to get a better understandnig of the tests required:

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/a304f506-8c22-472c-a93d-890ef5593bc2)

## Unit test

A unit test verifies, that a individual, isolated part work as expected. Often a unit test is linked to a method in your code. 
Unit testing is a process of testing an individual code of an application in isolation to ensure that the code is working fine. The testing is done in isolation to avoid any code interaction with dependencies.

- The primary characteristic of a unit test is that it is performed in isolation; that is, the code under test should not rely on external systems. 
- Unit tests are designed to ensure the code meets the developer’s expectations as intended.
- In addition, unit tests are carried out early in the development process to identify and eliminate the cost of bug fixes when the individual components are merged and tested as an entire system. 
- Unit testing is easily executed in comparison to Integration tests.

## Integration test

An integration test verifies, taht several units work together in harmondy. Often methods with database access are tested with an integration test.
Unlike in unit testing, an individual module is tested in isolation.

Integration testing covers the connection between two or more modules. 
The sole purpose of Integration testing is to ensure all the modules work fine without disturbing the functionalities of the modules that are put together. 

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/875e6420-dee9-49f3-aa78-a00dcddc89f2)

An example for a powerfull language for writing integration tests is [Kotlin](https://kotlinlang.org/).

## End2End test

A helping proxy, robot, testsuite, ... that behaves like a real user click around your app or consumes your API and verify that it functions correctly. This test is sometimes also called "functional testing".
Typically these will run the entire application (both frontend and backend) and your test will interact with the app just like a typical user would. An example of a testing suite is [cypress](https://www.cypress.io/).

## Static test
Sometimes theres is also one more baselayer which is called "static test". Normally this is done by your [linter](#use-a-linter) which catches typos and type errors as you write the code in your IDE.

# Test cases

We have previously talked a lot about test documentation. It’s an integral part of software testing, and one of its major players is the test case. When writing test cases, it’s important to select the correct style for the test case you are working on.

What is the goal? To validate what the software is supposed to do? To validate what it’s not supposed to do? Or is the goal to see if the software breaks down at a certain point? In general, there are three styles of test cases in software testing that cover these approaches:

1. Positive test cases
2. Negative test cases
3. Destructive test cases

## Positive Test Cases

Positive test cases test valid inputs to verify the software is doing what it’s supposed to do. The main purpose of this is to make sure the system isn’t throwing errors when it’s not supposed to. In general, positive testing ensures the system meets the requirements under positive scenarios and day-to-day use.

#### Examples of Positive Test Cases
Let’s consider a password creation field that should accept 5-10 characters and include only letters and/or numbers. Here are some positive test case examples:

- Password field should accept 5 characters
- Password field should accept 10 characters
- Password field should accept all numbers
- Password field should accept all letters
- Password field should accept a combination of letters & numbers

## Negative Test Cases

Negative test cases test invalid inputs and verify that the software is not doing what it is not supposed to do. The intent of negative testing is to ensure the system validates against invalid inputs by throwing errors or otherwise not allowing the system to perform in a certain away. Let’s consider the same password creation field example above and look at some examples of negative test cases.

### Examples of Negative Test Cases

- Password field should not accept 1-4 characters
- Password field should not accept any characters outside of numbers or letter (!@#.. etc)
- Password field should not accept 11 characters

In each of these tests, the system should not accept the input and it should result in some form of validation. The system should handle these validations gracefully, whether through error messages or other UI approaches to validation.

## Destructive Test Cases

The purpose of destructive test cases is to test what the system can handle until it breaks or “destructs”. Load testing and script injections are common approaches to destructive testing. Here are some examples of destructive testing.

### Examples of Destructive Test Cases
- Applying a significant load to the system which results in a failure
- Injecting JavaScript into a web form with malicious intent
- Fast-clicking in attempt to break a webpage

By performing some of these unpredictable scenarios, you’ll determine whether or not your application can handle these situations gracefully.

## Applying These Test Cases Styles In Software Testing

It’s easy to test the happy path (positive test cases), but it’s important to not overlook the other two styles of test cases (negative and destructive test cases). These three styles of test cases in software testing can be applied to a variety of different types of test cases such as [integration tests](#integration-test), non functional tests, [end2end tests](#end2end-test), and user acceptance tests. These approaches to testing have varying goals and purposes, and as a result, their test cases are very different.

By considering all angles of testing and writing positive, negative, and destructive test cases, your test coverage will be greater and your product will retain a higher level of quality.

# Manual Code Review

Code review is the most crucial step for writing quality code. Typically developers do code review at the Git Pull Request level, where modern Git platforms like GitHub, Azure DevOps, GitLab facilitating it. It will allow verifying the code before merging into the relevant branch.

However, no static analyzer at the moment is capable of entirely replacing a seasoned developer who is doing a manual review.
Therefore Qilin.Cloud is using the 4-eyes approval on QC, which means every pull request must be audited by 2 individual QualityControl engineers before it can be merged.

But reviewing code is not only part of external QC, we are evangelist of the [Clean as You Code](https://www.sonarsource.com/solutions/our-unique-approach/) ™️ approach (CaYC). By always committing clean code, it incrementally improve the overall quality of the application.
With CaYC the responsibility for new code stays with the developer who wrote it. Learn more about Clean as You Code ™️ here: [docs.sonarcloud.io/improving/clean-as-you-code](https://docs.sonarcloud.io/improving/clean-as-you-code/)

# Quality Gates

Quality gates set up conditions and guidelines that indicate if the project is analyzed to see if it meets the necessary criteria to move into the next phase.

Quality Gate help identifies the quality issues in code and blocks bad code before reaching the production environment. Following activities, we typically carried out in Quality Gates.

- Measure Test Coverage and ensure it’s above a certain level.
- Execute automated tests (Unit, Integration, E2E).
- Execute static code analysis.

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/bc7e59b4-4704-4fc3-b166-e2884c5a7560)

However, it is essential to understand the execution time and place these gates at the right place in the CI/CD pipeline.

For example, we can execute Unit Tests, Static Code Quality Analysis on top of the Pull Request while running Integration Tests and E2E tests after merging the code or periodically depending on the time and resources it requires.

Qilin.Cloud is using [sonarcloud](https://sonarcloud.io/) quality gate tests after each PR.

# Vulnerability Scanning

Vulnerability management is a key responsibility of any IT security teams and software development teams. It involves assessing, mitigating and reporting any security vulnerabilities in an organization’s systems and software.

A vulnerability scanner is an application that identifies any [CVS](https://www.cvedetails.com/vulnerability-list/vendor_id-442/CVS.html) vulnerabilities within the code. It scans the application’s codebase and notifies if any known vulnerabilities are placed within the code.

If you plan to start minimal, you can use the “npm audit” command in the CI/CD pipeline for JavaScript, Node library vulnerability analysis.

Qilin.Cloud automate vulnerability scanning through CI/CD pipelines with [sonarcloud](https://sonarcloud.io/).
We have implemented DevSecOps into our CI/CD pipeline to identify such vulnerabilities before deployed to a production system.

# Bug Bounty Program

Bug bounty programs, also called vulnerability reward programs (VRP), are initiatives that enable ethical hackers to use their technical skills to discover vulnerabilities in a company's network and get paid depending on the severity. Bug bounties enable organizations to harness the combined expertise of hackers from all around the world.

## The benefits of a bug bounty program

Bug bounty programs open organizations up to an array of talent, meaning organizations are not reliant on the limitations of their own testing methodologies, which might overlook certain vulnerabilities. Bug bounty programs are usually continuous -- the organization defines the scope and the bug bounty program exists for the lifetime of those in-scope services. This way, new vulnerabilities are discovered quickly, and organizations don't have to wait until the next pen testing cycle.

Organizations also only pay for each discovered vulnerability. If a company has a secure network, it can be extremely good value for money. The combined time hackers spend testing your network will likely exceed a standard pen test. When critical or high-risk vulnerabilities are discovered, however, the payment must be enough to incentivize skilled hackers to continue testing the system.

Qilin.Cloud has a bug bounty programm on [bugcrowd.com/qilincloud](https://bugcrowd.com/qilincloud).

## The challenges of a bug bounty program

Bug bounty programs come with their own challenges. They are hard to manage and expensive to run if an organization does not plan accordingly or lacks cybersecurity maturity.

As mentioned, organizations pay for each unique vulnerability disclosure. While also a potential benefit, costs can skyrocket if a network has multiple vulnerabilities. Security teams can also quickly become inundated with vulnerability reports due to the influx of people checking their network. These reports must be validated and then mitigated, which can be time-consuming.

Another challenge of bug bounty programs is organizations don't benefit from the close relationships that are[established with a pen testing team that knows the company's network. Enterprises usually have vulnerabilities with mitigating factors that are not visible from the outside or are considered an accepted risk. These can be explained to pen testers and adapted accordingly. In bug bounty programs, hackers have no knowledge of these vulnerabilities.

If your company is planning to create a bug bounty program, it must also consider trust. Inviting thousands of ethical hackers to target your network may put personal data at risk, especially if a serious vulnerability is discovered. Your company should ask, "Do we trust hackers to safely delete the data they've discovered?"

# Penetration Testing

## What is penetration testing

**Penetration testing** (or pentesting for short) is a type of security testing that is used to test the insecurity of a Company Environment. Whether it is an application or a network environment, it also attempts to exploit the vulnerabilities to determine whether unauthorized access or other malicious activity is possible. If a system is not secured, then any attacker can disrupt or take authorized access to that system.

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/d889fff3-4eec-4d7a-906c-b29e1908b7f0)

## Types of penetration testing

- PCI Penetration Testing
- Network Penetration Testing
- Application Penetration Testing
- Wireless Penetration Testing
- Infrastructure Penetration Testing

Penetration testing is an essential feature that needs to be performed regularly for securing the functioning of a system. In addition to this, it should be performed whenever −

- Security system discovers new threats by attackers.
- You add a new network infrastructure.
- You update your system or install new software.
- You relocate your office.
- You set up a new end-user program/policy.

Many clients have incorrect assumptions about penetration testing. They often schedule this type of project under false expectations, such as:

- After a penetration test, the company will be safe.
- A penetration test will find all of my vulnerabilities in its environment.
- A single penetration testing is enough for future business.

Companies who do penetration tests for these reasons do not get the real benefits of this service, and practically they will face disappointing outcomes in the future.

Unfortunately, every business works in a different way, and the value of conducting a penetration test varies in each case. Some businesses might manage IT security in a different way than others, and therefore a penetration test might be relevant in different ways. However, it is possible to find some common ground which will almost certainly apply to every organization.

## Manage the risk properly
For many organizations, one of the most popular benefits of penetration testing is that it will give you a baseline to work upon to cure the risk in a structured and optimal way. A penetration test will show you the list of vulnerabilities in the target environment and the risks associated with it. A high order evaluation of the risk will be performed so that the vulnerabilities can be reported as High/Medium/Low-risk issues.

The sequence of the risk will help you to tackle the highest risks first, and then others.

## Increase business continuity
Business continuity is the prime concern for any successful organization. A break in the business continuity can happen for many reasons. Lack of security loopholes is one of them.

Insecure systems suffer more breaches in their availability than the secured ones. Today attackers are hired by other organizations to stop the continuity of business by exploiting the vulnerabilities to gain the access and to produce a denial of service condition which usually crashes the vulnerable service and breaks the server availability.

## Protect clients, partners, and third parties

A security breach can affect not only the target organization but also their associated clients, partners and third parties working with it. Especially when there is a security breach in technology platforms like Qilin.Cloud.

However, if company schedules a penetration test regularly and takes necessary actions towards security, it will help professionals build trust and confidence in the organization.

## Helps to evaluate security investment
Penetration testing helps take a picture of the current security posture and an opportunity to identify potential breach points.

The penetration test will give us an independent view of the effectiveness of existing security processes, ensuring that configuration management practices have been followed correctly.

This is an ideal opportunity to review the efficiency of the current security investment. What needs to be improved and what is working and what is not working and how much investment needed to build the more secure environment in the organization. 

## Help protect public relationships and guard the reputation of a company

A good public relationship and company reputation are built up after taking many years struggle and hard work and with a huge amount of investment. This can be suddenly changed due to a single security breach. The viewpoint of the public for an organization is very sensitive to security issues and can have destructive consequences which may take years to repair. So if a proper penetrating test is conducted on a regular basis, it can create a strong wall for the unauthorized attackers who always tried to penetrate and gain the access in any organization.

## Comply with regulation or security certification

PCI DSS addresses penetration testing to relevant systems performed by qualified penetration testers.

The compliance section in the ISO27001 standard requires managers and system owners to perform regular (after every six months) security reviews and penetration tests, undertaken by competent testers.

## Helps to tests cyber-defense capability

During a penetration test, the target company’s security team should be able to detect multiple attacks and respond accordingly on time. Furthermore, if an intrusion is detected, the security and forensic teams should start investigations, and the penetration testers should be blocked and their tools removed.