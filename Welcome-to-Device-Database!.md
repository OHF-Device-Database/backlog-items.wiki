This is where we share our vision and goals for Device Database in the [Open Home Foundation](https://www.openhomefoundation.org/), including all the major decisions made and how to contribute to this initiative.

> [!NOTE]  
> This is a work in progress. Please [reach out to us in Discord](https://discord.com/channels/330944238910963714/1361754948949512203) if you wanted to know more or want to get actively involved in the conversation.

## Our Guiding Principles: Building the Device Database

* **Striving for a Single Source of Truth:** The Device Database will be built as an unbiased and trusted repository for smart home devices. It will strive for comprehensiveness and aim to be evergreen, accurately reflecting the evolving ecosystem. We are committed to a process of continuous improvement on its journey to becoming the single source of truth. We are aware this is not an easy endeavor but are committed to learning and improving along the way.

* **Enabling Informed Choice:** The database will be designed to empower users by surfacing all relevant variables for a decision. It will always aim for objectivity, presenting facts without judgment. Our guiding philosophy is that there are no "good" or "bad" devices—only different capabilities, compatibilities, trade-offs, and requirements for users to evaluate in order to take an informed decision. 

* **Human-Centric & Meaningful:** This database is being built for people, not as a mere collection of manufacturer specifications. What we consider "meaningful" is not carved in stone; it is an evolving concept that will be shaped by community feedback and real-world needs. We will prioritize capturing user-relevant information, starting with concepts like privacy implications, long-term battery performance, and the level of home access a device requires.

* **Sustainable & Principled:** We will build the database to be scalable and sustainable, operating efficiently within the [Open Home Foundation's](https://www.openhomefoundation.org/) resources. Its integrity is a foundational commitment: core principles will not be compromised, and the data will always remain independent of commercial influence.

* **A Communal Effort:** The database is envisioned as a living project, built by and for the community. We will develop simple and effective validation and contribution systems to encourage broad participation. We invite everyone to help enrich the database, guiding its growth into the foundational resource for the smart home ecosystem and single source of truth.

## Scope & Phases

We are taking an iterative approach to development, which means the final product will be shaped and refined as we build. While this emergent process means we don't have a final blueprint, we have established a clear target scope and a phased roadmap. The following milestones detail the objectives for each phase:

<img width="599" height="183" alt="Rollout stages" src="https://github.com/user-attachments/assets/92bdca95-0dea-4418-9a28-13197a2b219e" />

1. [Foundational MVP](https://github.com/orgs/OHF-Device-Database/projects/1/views/1?filterQuery=milestone%3A%22Foundational+MVP%22) 

This initial phase is focused on building and validating the core foundation. While gathering and structuring initial device data from consenting users it allows us to stress-test, uncover first edge cases and further refine before heading towards public-facing interfaces, i.e. releasing the device database to everyone for consumption.

This is what we are working on right now.

2. [MVP](https://github.com/orgs/OHF-Device-Database/projects/1/views/1?filterQuery=milestone%3A%22MVP%22)

Leveraging the insights from the Foundational MVP, this phase will focus on launching the first public, consumable version of the Device Database. The primary goals are to deliver initial value to users and further establishing a feedback loop. While the final scope of the initial release is flexible, it will be defined by a minimum viable set of device information. A core objective for this MVP is to also include an initial system that allows our community and the public to begin validating data and contributing to the database.

| **The MVP should**                                                                | **Why?**                                                                                                                                                                                                         |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Have an OPT IN for adding your existing HA info on devices into the database once | We need people's permission to send the info from their devices into the database. They should be on board with it.                                                                                              |
| Have a consumable database (public).                                              | We need to add value as soon as we can, there is no real value in kidnappping the information any further                                                                                                        |
| Have fields in this database coming from what we already know in HA Device        | Its info we already know about the devices                                                                                                                                                                       |
| Have 2-3 calculation fields we believe are going to be useful (TBD)               | It will show the guiding principle of how the database will be oriented in the future.                                                                                                                           |
| Have a way to make the database economically sustainable                          | It is about sustainability of the project, it needs to happen from the beginning.                                                                                                                                |
| Allow people to validate the information submitted about any device               | We need to avoid a funnel for moderation, plus the bias it implies - we need to find a way to allow people to +1 and -1 to the information provided, use our volume calculations to represent volume, etc. (TBD) |

3. Going further

For now, our focus is on releasing and analyzing the results of the Foundational MVP and the initial MVP. The insights we gather, coupled with continuous community feedback, will directly inform and guide the ongoing development.

## How can I contribute?

* Once available, please opt in to enable sharing of your anonymous device information to the Device Database. This will enable your Home Assistant to regularly push device information to the Device Database. Like with all other [analytics](https://analytics.home-assistant.io) data, we take privacy seriously and don't use / process personal identifiable data.