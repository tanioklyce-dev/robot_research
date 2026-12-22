# Capture: https://www.humanoidsdaily.com/news/lg-ul-3115-certification-cloid-vla-model
Captured 2026-12-22 via curl; visible article text from the lead paragraph to the paragraph on KIRIA and Halos (sponsor banners, newsletter prompts and related links trimmed; the comparison table flattened to text). Page metadata: datePublished 2026-12-22T07:02:40Z. Secondary source (trade news analysis).


UL Solutions has certified the vision-language-action (VLA) model that LG Electronics uses to control its CLOiD robots under UL 3115, its framework for evaluating the safety of AI-based products. LG announced the certificate in a press release on December 14 and calls it the world's first UL 3115 certification for AI software in industrial robots. The certificate covers the software and the processes LG uses to build and run it, not the robot hardware. Much of the evidence came from a proof-of-concept deployment of CLOiD on the production line at LG's factory in Tennessee.

Key Takeaways

Show all

UL Solutions certified LG's VLA model, which is built on NVIDIA Isaac GR00T 1.7. The certificate names the product "VLA for Manufacturing Process Specialized Robots" and cites UL 3115:2026.

The assessment covered the model and LG's data management, training, operations and governance. LG says the certificate does not apply to the robot's hardware.

Much of the evidence came from what LG calls an initial proof of concept with CLOiD at its Tennessee factory. LG has not published the tasks, the number of robots or any results.

The announcement comes three weeks before LG reveals a bipedal CLOiD at CES 2027, and the release is illustrated with an image of a bipedal robot. The certificate names manufacturing robots.

LG Electronics and UL Solutions representatives with the UL 3115 certificate for LG's VLA model. Credit: LG Electronics.

What was certified

A VLA model takes in camera images and instructions and outputs robot actions. LG says its model works alongside the robot's perception, motion planning and navigation systems, and that it helps the robot check an action before carrying it out and recover when an attempt fails. The model is built on NVIDIA Isaac GR00T 1.7, the open manipulation model NVIDIA has also released through Hugging Face's LeRobot library.

UL Solutions assessed both the model and the way LG handles it: how training data is managed, how the model is trained, how it is operated once deployed and who is accountable for it. The certificate shown in LG's photos is an "Artificial Intelligence Embedded Product Certificate" issued to LG Electronics Inc. for "VLA for Manufacturing Process Specialized Robots."

Song Si-yong, head of the Robotics Business Center at LG Electronics, said in the release that "we must be able to trust the AI that guides their decisions and movements." Wesley Kwok, vice president and general manager of UL Solutions' Energy and Industrial Automation group, said responsible AI "isn't only about performance."

Read by peopleshaping robotics atBoston Dynamics

NVIDIA

Toyota

Goldman Sachs

Unitree

Microsoft

Bosch

ARK Invest

1X

Samsung

BMW

Carnegie Mellon

NEURA Robotics

Google

Schaeffler

Morgan Stanley

XPeng

Amazon

Hyundai

SoftBank

Wandercraft

Qualcomm

ABB

ETH Zürich

Engineered Arts

Arm

Infineon

Ford

TDK

UC Berkeley

Boston Dynamics

NVIDIA

Toyota

Goldman Sachs

Unitree

Microsoft

Bosch

ARK Invest

1X

Samsung

BMW

Carnegie Mellon

NEURA Robotics

Google

Schaeffler

Morgan Stanley

XPeng

Amazon

Hyundai

SoftBank

Wandercraft

Qualcomm

ABB

ETH Zürich

Engineered Arts

Arm

Infineon

Ford

TDK

UC Berkeley

Read recent issues →

LG's "world's first" claim is footnoted. It rests on LG's own review of public information and on confirmation from UL Solutions as of December 2026, and it applies to AI software used in industrial robots.

What UL 3115 is

UL Solutions published UL 3115 on October 31, 2025. It is an Outline of Investigation rather than a full UL Standard. UL writes these outlines for emerging technologies that have no established standard, and it has said they can be updated faster than a standard and may later become one. The certificate LG received cites a 2026 edition, UL 3115:2026.

The outline assesses an AI system against three groups of requirements:

Technical: robustness and reliability, risk management, quality management and the functional safety of AI-based functions.

Ethical: fairness and bias, and data privacy and protection.

Governance: data collection and analysis, documentation and reporting, and lifecycle management.

UL describes UL 3115 as a horizontal evaluation meant to be used alongside product-specific standards. It does not replace the safety standards that apply to a robot as a machine.

LG is not the first company certified under UL 3115. In March 2026, UL Solutions issued its first certificates under the outline to an AI optimization agent in Qcells' data center energy management system and to Omniconn's Platform 4.0 smart building platform. LG's is the first for robot software.

How it differs from UL 3300

UL 3300 is the UL safety standard for robots used by or near consumers. QYRO, the personal-robot brand formerly called PrimeBOT, said in November that its Q1 humanoid and T1 robot had been certified to it. UL describes the two documents as complementary: UL 3300 "assesses the safety of the robot as a product," while UL 3115 evaluates the AI that drives it.

UL 3115UL 3300

What is evaluatedAI-based products, including standalone softwareThe robot as a product

Main topicsTechnical, ethical and governance requirements for the AIMechanical and electrical safety, fire and shock hazards, movement around people

Where it appliesConsumer, industrial, medical and building productsService, communication, information, education and entertainment robots; industrial environments are excluded

StatusOutline of Investigation, first published in October 2025US and Canadian national standard, published in May 2024

ExamplesLG's VLA model, plus Qcells and Omniconn softwareSimbe's Tally; Q1 and T1, according to QYRO

UL 3300 also began as an Outline of Investigation, issued in 2020, before it was published as a standard in 2024.

LG's certificate leaves out the robot's mechanical and electrical systems, which UL Solutions says need separate safety evaluations. UL 3300's scope leaves out robot functions that have no bearing on safety, and gives the accuracy of AI query responses as an example. A revision in August 2026 added test cases for robots that use AI in safety functions.

The Tennessee proof of concept

In August, when LG Corp. signed its humanoid agreement with NVIDIA, LG said it would put wheel-based CLOiD robots on the washing machine line at its Tennessee plant this year to collect real-world training data. The December release says the VLA model was tested while deployed on that production line, and that "much of the evidence" for the certificate came from the deployment.

LG describes the deployment as an initial proof of concept. The release does not say what tasks CLOiD performed, how many robots were involved, how long the trial ran or how often the robots succeeded. It also gives no certificate number or validity period, and does not say how the certificate is handled when LG retrains or updates the model.

A bipedal robot in the release

The image of an LG humanoid that accompanies the UL 3115 announcement. Credit: LG Electronics.

The release is illustrated with an image of a white bipedal humanoid that LG captions only as its humanoid robot. It has the same rounded head with a black face screen, box-shaped torso with a dark oval in the chest and dark waist section as the robot in LG's CES 2027 invitation. LG will reveal a bipedal CLOiD at its LG World Premiere press conference in Las Vegas on January 5.

The release does not say whether the certified model will run on the bipedal robot. The certificate covers a VLA for manufacturing robots, and the robots LG said in August it would send to the Tennessee line were wheel-based. LG has said it expects the home humanoid market to take shape around 2030 and will sell to research, public-sector and manufacturing customers first.

LG is working on robot-level safety separately. In November it signed an agreement with the Korea Institute for Robot Industry Advancement (KIRIA), the state agency that runs Korea's robot certification programmes, to put CLOiD through a domestic safety pilot certification and to help build the evaluation system for KIRIA's humanoid safety certification centre in Daegu. Under the August agreement, LG's NVIDIA-based humanoid is also due to use NVIDIA Halos for Robotics as its safety stack.
