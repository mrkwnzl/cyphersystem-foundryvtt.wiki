# PC Actors

| Value                                           | Data Path v2                                        | Data Path v1                             | Valid Values                      |
| ----------------------------------------------- | --------------------------------------------------- | ---------------------------------------- | --------------------------------- |
| **Basic Info**                                  |                                                     |                                          |                                   |
| Descriptor                                      | system.basic.descriptor                             | data.data.basic.descriptor               | String                            |
| Type                                            | system.basic.type                                   | data.data.basic.type                     | String                            |
| Focus                                           | system.basic.focus                                  | data.data.basic.focus                    | String                            |
| Additional Sentence Field                       | system.basic.additionalSentence                     | data.data.basic.additionalSentence       | String                            |
| Unmasked Form                                   | system.basic.unmaskedForm                           | data.data.settings.gameMode.currentSheet | "Maks", "Teen"                    |
| Tier                                            | system.basic.tier                                   | data.data.basic.tier                     | Integer                           |
| Effort                                          | system.basic.effort                                 | data.data.basic.effort                   | Integer                           |
| XP                                              | system.basic.xp                                     | data.data.basic.xp                       | Integer                           |
| Advancement: Stats                              | system.basic.advancement.stats                      | data.data.advancement.advStats           | Boolean                           |
| Advancement: Effort                             | system.basic.advancement.effort                     | data.data.advancement.advEffort          | Boolean                           |
| Advancement: Edge                               | system.basic.advancement.edge                       | data.data.advancement.advEdge            | Boolean                           |
| Advancement: Skill                              | system.basic.advancement.skill                      | data.data.advancement.advSkill           | Boolean                           |
| Advancement: Other                              | system.basic.advancement.other                      | data.data.advancement.advOther           | Boolean                           |
| **Pools**                                       |                                                     |                                          |                                   |
| Might Value                                     | system.pools.might.value                            | data.data.pools.might.value              | Integer                           |
| Might Max                                       | system.pools.might.max                              | data.data.pools.might.max                | Integer                           |
| Might Edge                                      | system.pools.might.edge                             | data.data.pools.mightEdge                | Integer                           |
| Speed Value                                     | system.pools.speed.value                            | data.data.pools.speed.value              | Integer                           |
| Speed Max                                       | system.pools.speed.max                              | data.data.pools.speed.max                | Integer                           |
| Speed Edge                                      | system.pools.speed.edge                             | data.data.pools.speedEdge                | Integer                           |
| Intellect Value                                 | system.pools.intellect.value                        | data.data.pools.intellect.value          | Integer                           |
| Intellect Max                                   | system.pools.intellect.max                          | data.data.pools.intellect.max            | Integer                           |
| Intellect Edge                                  | system.pools.intellect.edge                         | data.data.pools.intellectEdge            | Integer                           |
| Additional Pool Value                           | system.pools.additional.value                       | data.data.pools.additional.value         | Integer                           |
| Additional Pool Max                             | system.pools.additional.max                         | data.data.pools.additional.max           | Integer                           |
| **Combat Tab**                                  |                                                     |                                          |                                   |
| Recovery Roll                                   | system.combat.recoveries.roll                       | data.data.recoveries.recoveryRoll        | Roll Formula                      |
| One Action Recovery                             | system.combat.recoveries.oneAction                  |                                          | Boolean                           |
| One Action Recovery 2                           | system.combat.recoveries.oneAction2                 |                                          | Boolean                           |
| One Action Recovery 3                           | system.combat.recoveries.oneAction3                 |                                          | Boolean                           |
| One Action Recovery 4                           | system.combat.recoveries.oneAction4                 |                                          | Boolean                           |
| One Action Recovery 5                           | system.combat.recoveries.oneAction5                 |                                          | Boolean                           |
| One Action Recovery 6                           | system.combat.recoveries.oneAction6                 |                                          | Boolean                           |
| One Action Recovery 7                           | system.combat.recoveries.oneAction7                 |                                          | Boolean                           |
| Ten Minute Recovery                             | system.combat.recoveries.tenMinutes                 |                                          | Boolean                           |
| Ten Minute Recovery 2                           | system.combat.recoveries.tenMinutes2                |                                          | Boolean                           |
| One Hour Recovery                               | system.combat.recoveries.oneHour                    |                                          | Boolean                           |
| Ten Hour Recovery                               | system.combat.recoveries.tenHours                   |                                          | Boolean                           |
| Damage Track                                    | system.combat.damageTrack.state                     |                                          | "Hale", "Impaired", "Debilitated" |
| Apply Impaired State to Rolls & Calculatios     | system.combat.damageTrack.applyImpaired             |                                          | Boolean                           |
| Apply Debilitated State to Rolls & Calculations | system.combat.damageTrack.applyDebilitated          |                                          | Boolean                           |
| Total Armor Rating                              | system.combat.armor.ratingTotal                     |                                          | –                                 |
| Total Armor Speed Effort Cost                   | system.combat.armor.costTotal                       |                                          | –                                 |
| **Abilities Tab**                               |                                                     |                                          |                                   |
| Number of Prepared Spells                       | system.abilities.preparedSpells                     |                                          | Integer                           |
| **Equipment Tab**                               |                                                     |                                          |                                   |
| Cypher Limit                                    | system.equipment.cypherLimit                        |                                          | Integer                           |
| **Notes**                                       |                                                     |                                          |                                   |
| Notes Content                                   | system.notes                                        |                                          | String                            |
| **Description**                                 |                                                     |                                          |                                   |
| Description Content                             | system.description                                  |                                          | String                            |
| **General Settings**                            |                                                     |                                          |                                   |
| Game Mode                                       | system.settings.general.gameMode                    |                                          | "Cypher", "Unmasked", "Strange"   |
| Additional Sentence Field Active                | system.settings.general.additionalSentence.active   |                                          | Boolean                           |
| Additional Sentence Field Name                  | system.settings.general.additionalSentence.name     |                                          | String                            |
| Tags Active                                     | system.settings.general.tags.active                 |                                          | Boolean                           |
| Tags Name                                       | system.settings.general.tags.name                   |                                          | String                            |
| Hide Archive                                    | system.settings.general.hideArchive                 |                                          | Boolean                           |
| Background Image                                | system.settings.general.background.image            |                                          |                                   |
| Background Icon                                 | system.settings.general.background.icon             |                                          |                                   |
| **Skills Tab Settings**                         |                                                     |                                          |                                   |
| Sort Skills by Rating                           | system.settings.skills.sortByRating                 |                                          | Boolean                           |
| Name Category 1                                 | system.settings.skills.nameCategory1                |                                          | String                            |
| Name Category 2                                 | system.settings.skills.nameCategory2                |                                          | String                            |
| Name Category 3                                 | system.settings.skills.nameCategory3                |                                          | String                            |
| Name Category 4                                 | system.settings.skills.nameCategory4                |                                          | String                            |
| Power Shifts Active                             | system.settings.skills.powerShifts.active           |                                          | Boolean                           |
| Power Shifts Name                               | system.settings.skills.powerShifts.name             |                                          | Boolean                           |
| **Combat Tab Settings**                         |                                                     |                                          |                                   |
| Number of One Action Recoveries                 | system.settings.combat.numberOneActionRecoveries    |                                          | 1-7                               |
| Number of Ten Minute Recoveries                 | system.settings.combat.numberTenMinuteRecoveries    |                                          | 0-2                               |
| Lasting Damage Active                           | system.settings.combat.lastingDamage.active         |                                          | Boolean                           |
| Ammo Active                                     | system.settings.combat.ammo.active                  |                                          | Boolean                           |
| **Abilities Tab Settings**                      |                                                     |                                          |                                   |
| Name Category 1                                 | system.settings.abilities.nameCategory1             |                                          | String                            |
| Name Category 2                                 | system.settings.abilities.nameCategory2             |                                          | String                            |
| Name Category 3                                 | system.settings.abilities.nameCategory3             |                                          | String                            |
| Name Category 4                                 | system.settings.abilities.nameCategory4             |                                          | String                            |
| Name Spells                                     | system.settings.abilities.nameSpells                |                                          | String                            |
| **Equipment Tab Settings**                      |                                                     |                                          |                                   |
| Currency Active                                 | system.settings.equipment.currency.active           |                                          | Boolean                           |
| Hide Currency Names                             | system.settings.equipment.currency.hideNames        |                                          | Boolean                           |
| Number of Currency Categories                   | system.settings.equipment.currency.numberCategories |                                          | 1-6                               |
| Name Category 1                                 | system.settings.equipment.currency.nameCategory1    |                                          | String                            |
| Name Category 2                                 | system.settings.equipment.currency.nameCategory2    |                                          | String                            |
| Name Category 3                                 | system.settings.equipment.currency.nameCategory3    |                                          | String                            |
| Name Category 4                                 | system.settings.equipment.currency.nameCategory4    |                                          | String                            |
| Name Category 5                                 | system.settings.equipment.currency.nameCategory5    |                                          | String                            |
| Name Category 6                                 | system.settings.equipment.currency.nameCategory6    |                                          | String                            |
| Quantity 1                                      | system.settings.equipemt.currency.quantity1         |                                          | Integer                           |
| Quantity 2                                      | system.settings.equipemt.currency.quantity2         |                                          | Integer                           |
| Quantity 3                                      | system.settings.equipemt.currency.quantity3         |                                          | Integer                           |
| Quantity 4                                      | system.settings.equipemt.currency.quantity4         |                                          | Integer                           |
| Quantity 5                                      | system.settings.equipemt.currency.quantity5         |                                          | Integer                           |
| Quantity 6                                      | system.settings.equipemt.currency.quantity6         |                                          | Integer                           |
| Cyphers Active                                  | system.settings.equipment.cyphers.active            |                                          | Boolean                           |
| Cyphers Name                                    | system.settings.equipment.cyphers.name              |                                          | String                            |
| Artifacts Active                                | system.settings.equipment.artifacts.active          |                                          | Boolean                           |
| Artifacts Name                                  | system.settings.equipment.artifacts.name            |                                          | String                            |
| Oddities Active                                 | system.settings.equipment.oddities.active           |                                          | Boolean                           |
| Oddities Name                                   | system.settings.equipment.oddities.name             |                                          | String                            |
| Materials Active                                | system.settings.equipment.materials.active          |                                          | Boolean                           |
| Materials Name                                  | system.settings.equipment.materials.name            |                                          | String                            |