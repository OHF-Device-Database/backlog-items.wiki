This is where we share our vision and goals for Device Database in the [Open Home Foundation](https://www.openhomefoundation.org/), including all the major decisions made and how to contribute to this initiative.

> [!NOTE]  
> This is a work in progress. Please [reach out to us in Discord](https://discord.com/channels/330944238910963714/1361754948949512203) if you wanted to know more or want to get actively involved in the conversation.

# Northstar - General principles

**Device Database is the source of truth**: It aims to be unbiased, trusted, complete, evergreen. It should aim to represent the reality of the devices used in the ecosystem. We know it will be hard and probably not realistic, but we should aim to keep adding and improving constantly.

**Device Database respects choice**: It should always help us see all the variables affecting our choice and not shame/praise anyone for any particular pick. There should be no "good" and "bad" devices, but just devices that work (best) under certain circumstances, and that are harder or easier to set up, maintain, etc.

**Device Database is meaningful for people**: We don't need to create a manufacturer information database. We need to create it for the people using it - let's represent things like privacy, how durable its battery is, what level of home access you need, etc. (Again, note that these are some wild ideas as examples, please don't take them as THIS NEEDS / IS GOING TO HAPPEN).

**Device Database is sustainable and scalable:** We find a way to make it use the resources of the [Open Home Foundation](https://www.openhomefoundation.org/) wisely, and never compromising any of its core principle, e.g. modify entries through donations by manufacturers).

**Device Database is a communal effort:** We plan to incorporate a (simple) validation and editing system enabling a quick publishing process. To become fully representative everyone is welcome to contribute to enrich the database further to provide a solid foundation for becoming the single source of truth of devices used throughout the smart home ecosystem.

# Scope - MVP and follow-ups

We don't have a final view of the exact product we will be shipping, because it needs to be built based on iterations. We do have however a level of scope that we aim to cover and milestones that reflect what should be achieved in each phase:

1. [Foundational MVP](https://github.com/orgs/OHF-Device-Database/projects/1/views/1?filterQuery=milestone%3A%22Foundational+MVP%22) - called like this because there is no end value for the user, just a phase of research. We gather device information into the database to contrast the architecture decided, see potential edge cases, and foresee things that need to be adapted before the database is something consumable.
--- This is what we are doing right now.
2. MVP - it will have a website to navigate and some calculations to display relevant device information, and a way for users to contribute to validate and add to this information.

| **The MVP should**                                                                | **Why?**                                                                                                                                                                                                         |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Have an OPT IN for adding your existing HA info on devices into the database once | We need people's permission to send the info from their devices into the database. They should be on board with it.                                                                                              |
| Have a consumable database (public).                                              | We need to add value as soon as we can, there is no real value in kidnappping the information any further                                                                                                        |
| Have fields in this database coming from what we already know in HA Device        | Its info we already know about the devices                                                                                                                                                                       |
| Have 2-3 calculation fields we believe are going to be useful (TBD)               | It will show the guiding principle of how the database will be oriented in the future.                                                                                                                           |
| Have a way to make the database economically sustainable                          | It is about sustainability of the project, it needs to happen from the beginning.                                                                                                                                |
| Allow people to validate the information submitted about any device               | We need to avoid a funnel for moderation, plus the bias it implies - we need to find a way to allow people to +1 and -1 to the information provided, use our volume calculations to represent volume, etc. (TBD) |