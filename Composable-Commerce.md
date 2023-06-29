# Table of Contents

- [Change is a constant](#change-is-a-constant)
- [The monolith](#the-monolith)
- [First of all, the head needs some "Composable Thinking"](#first-of-all--the-head-needs-some--composable-thinking)
  * [Status Quo: Brick by Brick building further Monoliths?](#status-quo--brick-by-brick-building-further-monoliths)
  * [Monolith against Business](#monolith-against-business)
  * [Monolith against Customer](#monolith-against-customer)
- [Advantages of Composable Thinking](#advantages-of-composable-thinking)
- [„Composable Technology“ and „Composable Architecture“](#-composable-technology--and--composable-architecture)
- [Wind of Change: The Composable Enterprise Model](#wind-of-change--the-composable-enterprise-model)
- [Conclusion](#conclusion)

***

# Change is a constant

Reacting quickly to changes - whether positive or negative - is a business value that is crucial for companies' success.

In practice, companies regularly struggle with this. Almost all circumstances in today's world marketplaces change so dynamically that it is exhausting to keep up.
One obstacle is the information structures and architectures that have grown historically over time in the company.

# The monolith

These monolithic software systems and architectures are tightly integrated overall structures and tend to become increasingly "hardened" as the application evolves. This makes it difficult to isolate individual services in order to change them or compose new functions with new business value. Because of this tight integration, changes always have a direct and indirect impact on the entire monolith.

The latest software technologies, as well as the use of cloud services and architectures, now offer a far more flexible design, which can be of existential importance for companies in the long term.

The essence of Composable Commerce is a completely opposite and granular approach ("botton-up" instead of "top-down"). When all processes in the company follow this approach, it is called the Composable Enterprise Model - but more on that later.

This wiki page sheds light on the big picture behind this new approach and at the same time provides suggestions to:

- recognise your own monolithic structures (in technology and organisational form)
- dissolve monolithic structures piece by piece
- make your IT more sustainable, efficient and future-proof for the future with new approaches

The big vision behind Composable Commerce is that IT can be re-orchestrated and optimised with ease.

# First of all, the head needs some "Composable Thinking"

## Status Quo: Brick by Brick building further Monoliths?

Realise that you are building your monolith:

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/3b3de1af-b80d-4b24-9f55-89c70e9614e7)

The traditional model of a typical enterprise platform is tightly coupled and interwoven as an almost inseparable unit. Systems are interdependent and form the "big picture". Even a "[best of breed](https://github.com/QilinCloud/QilinCloud/wiki/Best-of-Breed)" of "smaller monoliths" does not improve this. **For Composable Commerce, it is important to dissolve the monolith in the medium term and make solutions more granular**. New IT projects in the direction of "Composable" are the future.

## Monolith against Business

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/41439282-6c0e-47d2-932d-afc64e36a9cc)

A monolith consists of dependencies that run through all architectural layers. A [best of breed](https://github.com/QilinCloud/QilinCloud/wiki/Best-of-Breed) is difficult to realise.

This structure makes overall maintainability and the company's reaction speed more difficult and lowers the ROI. "Moving the whole monolith" with all the changes to this construct is not sustainable.

## Monolith against Customer

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/bb5059b7-24a4-4b1a-9ad5-bf611ef9f7e3)

Individual customer channels are difficult to implement and the customer journey and experience suffers throughout. Customer insights and consent management are difficult to implement across channels. In contrast, Composable Thinking is a new way of thinking. There are fundamental design principles that need to be adhered to on the way to a Composable Commerce business. Therefore, it is recommended that every new IT project follows these principles.

# Advantages of Composable Thinking

1. **speed through experience**
Risk avoidance, long project times and project stability is the traditional logic. Today, companies make better use of risk and experience in short, flexible projects and thus obtain modular IT products for a Composable Commerce architecture.

2. **Agility through modularity**
Modularisation and "interface contracts" (design by contract) help in the agile development of individual components without affecting other components. The dependencies in the implementation of changes decrease and agility increases.

3. **better management through orchestration**
Top-down design of the technologies used and common paradigms enables better integration, control and makes complex structures manageable and safer.

4. **resilience through autonomy**
Creation of encapsulated, autonomous business objects that communicate with each other but run autonomously and independently. Additional automations reduce error rates in administration and maintain autonomy.

💡 This applies to technology as well as to people and organisations.

# „Composable Technology“ and „Composable Architecture“

These new ways of thinking and principles require appropriate technology to make this "thinking" a reality. Many software manufacturers have already recognised this and support, for example, an API-first approach and headless support in newer versions.

Composable architectures can be built with the right tools, open ecosystems, low-code platforms, cloud native and event-driven architecture. The so-called [MACH architecture](https://github.com/QilinCloud/QilinCloud/wiki/MACH-Alliance) has become popular, which summarises the interaction of the necessary requirements in principle.

# Wind of Change: The Composable Enterprise Model

Basically, you are transforming - technologically speaking - 20-year-old processes and IT systems into, granular, encapsulated and reusable business capabilities based on a common, unified communication and information architecture.

The paradigm is: In the past, monolithic information architectures were built due to technology and communication, which in the end dictated the business capability, processes and operating model of the enterprise in the long run and quite often missed the actual goals. However, no one is to blame for this. For one thing, the technology was not as advanced as it is today. For another, companies are forced to design these systems in such a way that they correspond to their own internal communication structures. See Conway's Law Companies, for example, develop websites that fit their own internal structure and do not primarily satisfy the information needs of the users for whom these websites were originally intended.

With a Composable Enterprise Architecture, you get rid of this technology corset and at the same time regain the necessary agility to focus on customer needs. Through a company-wide communication standard, you consistently regulate and standardise the communication of involved interfaces, people and systems. Dealing with errors in a message-driven IT architecture and with its interpersonal dependencies are also important building blocks for successful change.

You define and describe:

- all your business capabilities (key success factors: status quo and future?)
- your operational and business models (how they work, how they generate your profits)
- your communication and information capabilities
- and all business objects, people and processes derived from them (e.g. account management, HR management, order management and procurement processes, credit assessments, resources and data references, analyses, etc.).

and translate these technologically into encapsulated, well-composed, reusable software components for individual business processes and their users.
When describing your own capabilities, focus on information and the people and not primarily on technology and the processes that are created anyway.

**Processes can be reused, scaled, modified and exchanged at will, without changes - as with monolithic architectures - directly affecting adjacent systems, communication or the entire business architecture.**

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/59752e22-a278-4711-8aba-da254efe6a7f)

Such profound changes are not realised in one project. Nevertheless, this mindset is crucial for success and implementing new projects in key areas as [MACH](https://github.com/QilinCloud/QilinCloud/wiki/MACH-Alliance) core services is the better strategic decision in the long term.
This means: Become aware of your business and your capabilities. Form teams and departments that live and are responsible for this vision. This also includes the corresponding technical affinity. Because this is where most projects and companies fail.

The goal is to view the entire set of business processes, organisations and relationships among them, functions and technologies as a set of reusable process components that are configured as needed.

No lengthy implementation projects or IT products are delivered as microservices, but rather composed applications that fit into an overall architecture as a "business capability" -- the so-called packaged business capabilities.

# Conclusion

Whereas before the motto was: "Never change a running system", now it is varied, implemented, expanded, refactored, optimized and newly networked. The core technologies are [MACH](https://github.com/QilinCloud/QilinCloud/wiki/MACH-Alliance), Cloud and a strong [Technology Platform](https://github.com/QilinCloud/QilinCloud/wiki/Technology-Platform) as baselayer.

![image](https://github.com/QilinCloud/QilinCloud/assets/130165257/3322463e-1f6f-450d-86ab-f2ae7ccb6a54)

With a Composable Commerce architecture, companies are well prepared for future challenges and constant change.

This is accompanied by extensive change management and initially increased costs in the transformation phase. This is part of the risk, which is further minimised with trusted system integrators for consulting, analysis and design of architectures as well as the right approach.

Because companies rarely start from a greenfield site, a step-by-step transition through hybrid system worlds lends itself to the transition.
Many manufacturers are already adapting their software to make it cloudnative. Microservices, API-first, Composable and Headless ([MACH](https://github.com/QilinCloud/QilinCloud/wiki/MACH-Alliance)) are the most important keywords for the new software evaluations. Experienced service providers and software integrators provide valuable guidance on how to get started with Composable Business.

Companies will be rewarded with a flexible, individual and easily customisable ecosystem for their unique business, which meets modern trading requirements.