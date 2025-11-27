This is where we are currently sharing our vision and goals for the [Open Home Foundation](https://www.openhomefoundation.org/) "Device Database", including all the major decisions made and how to further contribute to this initiative. 

> [!NOTE]  
> This is a work in progress. Please [reach out to us in Discord](https://discord.com/channels/330944238910963714/1361754948949512203) if you wanted to know more or want to get actively involved in the conversation.

We are going to move this page to its final location once we have our framework ready.

## Our Guiding Principles

* **Striving for a Single Source of Truth:** The Device Database will be built as an unbiased and trusted repository for smart home devices. It will strive for comprehensiveness and aim to be evergreen, accurately reflecting the evolving smart home ecosystem. We are committed to a process of continuous improvement on its journey to ultimately becoming the single source of truth. We are aware this is not an easy endeavor but are committed to learning and improving along the way.

* **Enabling Informed Choice:** The Device Database will be designed to empower users by surfacing all relevant variables for a decision. It will always aim for objectivity, presenting facts without judgment. Our guiding philosophy is that there are no "good" or "bad" devices — only different capabilities, compatibilities, trade-offs, and requirements for users to evaluate in order to take an informed decision. 

* **Human-Centric & Meaningful:** This Device Database is being built for people like you, not just as a mere collection of manufacturer specifications. What we consider "meaningful" is not carved in stone; it is an evolving concept that will be shaped by community feedback and real-world needs. We will prioritize capturing user-relevant information, starting with concepts like privacy implications, long-term battery performance, and the level of home access a device requires.

* **Sustainable & Principled:** We will build the database to be scalable and sustainable, operating efficiently within the [Open Home Foundation's](https://www.openhomefoundation.org/) resources. Its integrity is a foundational commitment: core principles will not be compromised, and the data will always remain independent of commercial influence. 

* **A Communal Effort:** The database is envisioned as a living project, built by and for the community. We will develop simple and effective validation and contribution systems to encourage broad participation. We invite everyone to help enrich the database, guiding its growth into the foundational resource for the smart home ecosystem and single source of truth.

## When is it going to be available?

We are taking an iterative approach for launching the Device Database. This means that the final product will be shaped and refined as we build and progress. While this emergent process means we don't have a final blueprint, we have established a clear target scope and a phased roadmap. The following milestones detail the objectives for each phase:

<img width="599" height="183" alt="Rollout stages" src="https://github.com/user-attachments/assets/92bdca95-0dea-4418-9a28-13197a2b219e" />

### 1. [Foundational MVP](https://github.com/orgs/OHF-Device-Database/projects/1/views/1?filterQuery=milestone%3A%22Foundational+MVP%22) 

This initial phase is focused on building and validating the core foundation. While gathering and structuring initial device data from our consenting users it allows us to stress-test, uncover first edge cases and further refine before heading towards public-facing interfaces, i.e. releasing the Device Database to everyone for consumption and further enrichment.

> [!NOTE] 
> This is what we are currently working on.

### 2. [MVP](https://github.com/orgs/OHF-Device-Database/projects/1/views/1?filterQuery=milestone%3A%22MVP%22)

Leveraging the insights from the Foundational MVP, this phase will focus on launching the first public, consumable version of the Device Database. The primary goals are to deliver initial value to our users and further establishing a feedback loop. While the final scope of the initial release is flexible, it will be defined by a minimum viable set of device information and ways to interact with it. A core objective for this MVP is to also include an initial system that allows our community and the public to begin validating data and contributing to the database.

| **The MVP should**                                                                | **Why?**                                                                                                                                                                                                         |
|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Have an opt-in and opt-out for submitting your HA device info to the device database.  | We need user's permission for the HA instance to send device information to the database with a strict privacy focus in place.                                                                                              |
| Have a public consumable interface for the database.                                              | We need to share the device information collected as soon as possible to create value for our community and public audience.                                                                                                         |
| Have first 2-3 metrics we believe are going to be useful for consumption.               | It will show the guiding principle of how the device database will be oriented going further.                                                                                                                           |
| Have a way to make the database economically sustainable.                          | To remain sustainable we need to evaluate measures in place to make that happen. For now, (optional) affiliate links displayed on the public device page might be an option.                                                                                                                                |
| Allow everyone to validate the information submitted about any device               | We need to avoid a funnel for moderation, plus the bias that comes with it. We need to find a way to allow people to e.g. +1 and -1 to the information provided or provide more context.|
| Allow everyone to enrich the information by e.g. art work               | In addition to having valid data we also aim to have it appealing for consumption. This includes for instance having a nice product image. |

### 3. Going further

For now, our focus is on releasing and analyzing the results of the Foundational MVP as a baseline for the initial MVP thereafter. The insights we gather, coupled with continuous community feedback, will directly inform and guide the further development.

## How can I contribute?

* Once available (we are going to announce it), please opt in to start contributing your (anonymous) device information to the Device Database. Doing so will enable your Home Assistant instance to regularly submit your device information according to a publicly available submission protocol. Like with all other [analytics](https://analytics.home-assistant.io) data, we take privacy seriously and don't use / process personal identifiable data. Rest assured, you can opt out again at any time.

# Our submission protocol

→ [POST]  /api/v1/snapshot/<snapshot-version>
‣ HA should submit a snapshot every 24h starting at a randomized epoch
‣ the snapshot version is numeric, currently 1
———     header     ———
content-type: application/json
user-agent: home-assistant/<version-triplet>
x-device-database-submission-identifier?: <submission-identifier>
‣ optional for initial request, for subsequent requests the identifier returned by the submission endpoint should be provided
———  request body  ———
`{`
`"<integration>": {`
`"devices": [`
`{`
`"entities": [`
`{`
						`"assumed_state": <boolean | null>,`
		`"domain": <string>,`
						`"entity_category": <string | null>,`
			`"has_entity_name": <boolean>,`
					`"original_device_class": <string | null>,`
				`"unit_of_measurement": <string | null>`
					`},`
					`<...>`
`],`
`"entry_type": <string | null>,`
`"has_configuration_url": <boolean>,`
`"sw_version": <string | null>,`
`"hw_version": <string | null>,`
`"manufacturer": <string | null>,`
`"model_id": <string | null>,`
`"model": <string | null>,`
`"via_device": <[<string>, <integer>] | null>`
			`},`
			`<...>`
`],`
`"entities": [`
`{`
`"assumed_state": <boolean | null>,`
`"domain": <string>,`
`"entity_category": <string | null>,`
`"has_entity_name": <boolean>,`
`"original_device_class": <string | null>,`
`"unit_of_measurement": <string | null>`
`},`
`<...>`
`]`
`},`
`<...>`
`}`

← [200]
———     header     ———
content-type: application/json
———      body      ———
{
	"submission_identifier": "<submission-identifier>"
}
← [400]
———     header     ———
content-type: application/json
———      body      ———
`{ `
`"message": <string>`
`"kind": "malformed-submission"`
`}`
← [400]  
———     header     ———
content-type: application/json
———      body      ———
`{ `
`"message": <string>, `
`"kind": "invalid-submission-identifier"`
`}`
‣ HA should not attempt another submission with the provided submission identifier
← [400]  
———     header     ———
content-type: application/json
———      body      ———
`{ `
`"message": <string>, `
`"kind": "expired-submission-identifier-reuse"`
`}`
‣ HA should not attempt another submission with the provided submission identifier
← [503]
———     header     ———
content-type: text/plain
———      body      ———
<reason>
‣ HA should try again later; indicates that DDB is having availability trouble

the reputation identifier should be treated opaquely by HA
