# Space Race Traits
### Tolerate hot temperature (TOLERATE_HOT) - Cost: +1
 * Group: Temperature
 * Description: Race is able to tolerate hot temperature on planets.
 * Conflicts with following:
    * TOLERATE_LAVA
    * INTOLERATE_HOT

### Slow learners (SLOW_LEARNERS) - Cost: -2
 * Group: Community
 * Description: Leaders gain only half of experience.
 * Conflicts with following:
    * QUICK_LEARNERS

### Slow metabolism (SLOW_METABOLISM) - Cost: 0
 * Group: Metabolism
 * Description: Leaders live a longer life due slower metabolism but troops fight with less power.
 * Conflicts with following:
    * CONSTRUCTED_POP

### Fast food production (FAST_FOOD_PROD) - Cost: +2
 * Group: Skills
 * Description: Farmers work 100% faster than regular farmers.
 * Conflicts with following:
    * ENERGY_POWERED
    * LITHOVORIC

### Fast population growth (FAST_GROWTH) - Cost: +2
 * Group: Reproduction
 * Description: Population grows 150% faster than normally
 * Conflicts with following:
    * SLOW_GROWTH
    * CONSTRUCTED_POP
    * FIXED_GROWTH
    * LIMITED_GROWTH

### Tolerate extreme radiation (TOLERATE_EXTREME_RADIATION) - Cost: +3
 * Group: Radiation
 * Description: Race is able to tolerate extremely high radiation on planets.
 * Conflicts with following:
    * TOLERATE_NO_RADIATION
    * TOLERATE_HIGH_RADIATION

### Intolerate hot temperature (INTOLERATE_HOT) - Cost: -1
 * Group: Temperature
 * Description: Race is unable to tolerate hot temperature on planets.
 * Conflicts with following:
    * TOLERATE_LAVA
    * TOLERATE_HOT

### Natural leaders (NATURAL_LEADERS) - Cost: +1
 * Group: Community
 * Description: Race has more natural leaders, one less population is required for training a leader.

### Impractical (IMPRACTICAL) - Cost: -2
 * Group: Skills
 * Description: Anatomy or cognitive abilities of the race negatively impact it's production capabilities.
 * Conflicts with following:
    * HANDY

### Tolerate cold temperature (TOLERATE_COLD) - Cost: +1
 * Group: Temperature
 * Description: Race is able to tolerate cold temperature on planets.
 * Conflicts with following:
    * TOLERATE_LAVA
    * INTOLERATE_COLD

### Radiosynthesis (RADIOSYNTHESIS) - Cost: +3
 * Group: Metabolism
 * Description: Required sustenance (food) for population is covered by 1 per existing population up to planet's radiation level.
 * Conflicts with following:
    * PHOTOSYNTHESIS
    * ENERGY_POWERED
    * LITHOVORIC
    * FAST_FOOD_PROD

### Very long life span (VERY_LONG_LIFE_SPAN) - Cost: +2
 * Group: Life span
 * Description: Very long life span for leaders. Leaders live about 20 star years longer than average.
 * Conflicts with following:
    * LONG_LIFE_SPAN
    * SHORT_LIFE_SPAN
    * CYBORG_LIFE_SPAN
    * ROBOTIC

### Low gravity being (LOW_GRAVITY_BEING) - Cost: -1
 * Group: Gravity
 * Description: Race is use to work in low gravity conditions. Working in normal or high gravity is much more challenging.
 * Conflicts with following:
    * HIGH_GRAVITY_BEING
    * ZERO_GRAVITY_BEING

### Fixed maximum population growth (FIXED_GROWTH) - Cost: -4
 * Group: Reproduction
 * Description: Population grows always with fixed speed.
 * Conflicts with following:
    * CONSTRUCTED_POP
    * FAST_GROWTH
    * LIMITED_GROWTH

### Long life span (LONG_LIFE_SPAN) - Cost: +1
 * Group: Life span
 * Description: Long life span for leaders. Leaders live about 10 star years longer than average.
 * Conflicts with following:
    * SHORT_LIFE_SPAN
    * VERY_LONG_LIFE_SPAN
    * CYBORG_LIFE_SPAN
    * ROBOTIC

### Eat less (EAT_LESS) - Cost: +3
 * Group: Metabolism
 * Description: Required sustenance (food) for population is 50% less than normal requirement.
 * Conflicts with following:
    * ENERGY_POWERED
    * PHOTOSYNTHESIS

### Slow population growth (SLOW_GROWTH) - Cost: -2
 * Group: Reproduction
 * Description: Population grows 50% slower than normally
 * Conflicts with following:
    * FAST_GROWTH
    * CONSTRUCTED_POP

### Photosynthesis (PHOTOSYNTHESIS) - Cost: +2
 * Group: Metabolism
 * Description: Requires water to survive, does not require food survive. Can built more water supplies.
 * Conflicts with following:
    * LITHOVORIC
    * FAST_FOOD_PROD
    * ENERGY_POWERED
    * RADIOSYNTHESIS
    * EAT_LESS

### Cyborg life span (CYBORG_LIFE_SPAN) - Cost: +3
 * Group: Life span
 * Description: Cyborgs live exceptionally long life, since those can be repaired. Leaders live about 70 star years longer than average.
 * Conflicts with following:
    * LONG_LIFE_SPAN
    * SHORT_LIFE_SPAN
    * VERY_LONG_LIFE_SPAN
    * ROBOTIC

### Solitary (SOLITARY) - Cost: -1
 * Group: Community
 * Description: Race is not able to tolerate dense population. Maximum population is 2 lower than normally.
 * Conflicts with following:
    * COMMUNAL

### Repulsive (REPULSIVE) - Cost: -1
 * Group: Physical
 * Description: Be it because of it's bad looks or habits, others tend to dislike the race. Diplomacy suffers as a consequence.
 * Conflicts with following:
    * NATURAL_CHARM
    * DISGUSTING

### Mercantile (MERCANTILE) - Cost: +1
 * Group: Skills
 * Description: Receives +1 additional credit from each credit-producing building and 50% more from trade routes.

### Weak war resilience (WEAK_WAR_RESILIENCE) - Cost: -2
 * Group: War resilience
 * Description: Population can sustain war 20 star years less without fatigue.
 * Conflicts with following:
    * GOOD_WAR_RESILIENCE
    * EXCELLENT_WAR_RESILIENCE
    * POOR_WAR_RESILIENCE

### Robotic (ROBOTIC) - Cost: +3
 * Group: Special
 * Description: Race is robotic. It makes it immune to some biological effects and leaders cannot die from old age.
 * Conflicts with following:
    * LONG_LIFE_SPAN
    * SHORT_LIFE_SPAN
    * VERY_LONG_LIFE_SPAN
    * CYBORG_LIFE_SPAN

### Lithovoric (LITHOVORIC) - Cost: 0
 * Group: Metabolism
 * Description: Eats minerals instead of food. This life-long bond with earth consquently results in talent for mining.
 * Conflicts with following:
    * ENERGY_POWERED
    * FAST_FOOD_PROD
    * PHOTOSYNTHESIS
    * RADIOSYNTHESIS

### Massive size (MASSIVE_SIZE) - Cost: +3
 * Group: Physical
 * Description: Massive size, that ships are more robust and leaders live a longer life.

### Powered (ENERGY_POWERED) - Cost: +1
 * Group: Metabolism
 * Description: Consumes energy credits instead of food at a rate of 1 credit per 4 population.
 * Conflicts with following:
    * LITHOVORIC
    * FAST_FOOD_PROD
    * PHOTOSYNTHESIS
    * RADIOSYNTHESIS
    * EAT_LESS

### Fast culture (FAST_CULTURE) - Cost: +1
 * Group: Skills
 * Description: Fast culture speed from artist population.
 * Conflicts with following:
    * SLOW_CULTURE

### Very fast research (VERY_FAST_RESEARCH) - Cost: +3
 * Group: Skills
 * Description: Very fast research speed from scientist population.
 * Conflicts with following:
    * SLOW_RESEARCH
    * FAST_RESEARCH

### Quick learners (QUICK_LEARNERS) - Cost: +2
 * Group: Community
 * Description: Leaders gain twice faster experience.
 * Conflicts with following:
    * SLOW_LEARNERS

### Disgusting (DISGUSTING) - Cost: -3
 * Group: Physical
 * Description: Race's habits or appearance are so unnaceptable to other races that race's attempts to do diplomacy are practically futile.
 * Conflicts with following:
    * NATURAL_CHARM
    * REPULSIVE

### Tolerate high radiation (TOLERATE_HIGH_RADIATION) - Cost: +2
 * Group: Radiation
 * Description: Race is able to tolerate high radiation on planets.
 * Conflicts with following:
    * TOLERATE_NO_RADIATION
    * TOLERATE_EXTREME_RADIATION

### Constructed (CONSTRUCTED_POP) - Cost: -2
 * Group: Reproduction
 * Description: Breeds by external process, where individuals are "constructed" in some way.
 * Conflicts with following:
    * SLOW_GROWTH
    * FAST_GROWTH
    * FIXED_GROWTH
    * LIMITED_GROWTH
    * SLOW_METABOLISM

### Short life span (SHORT_LIFE_SPAN) - Cost: -1
 * Group: Life span
 * Description: Short life span for leaders. Leaders live about 10 star years below average.
 * Conflicts with following:
    * LONG_LIFE_SPAN
    * VERY_LONG_LIFE_SPAN
    * CYBORG_LIFE_SPAN
    * ROBOTIC

### High gravity being (HIGH_GRAVITY_BEING) - Cost: +1
 * Group: Gravity
 * Description: Race is use to work in high gravity conditions. Working in normal or low gravity is much lighter.
 * Conflicts with following:
    * LOW_GRAVITY_BEING
    * ZERO_GRAVITY_BEING

### Intolerate cold temperature (INTOLERATE_COLD) - Cost: -1
 * Group: Temperature
 * Description: Race is unable to tolerate cold temperature on planets.
 * Conflicts with following:
    * TOLERATE_COLD

### Slow culture (SLOW_CULTURE) - Cost: -1
 * Group: Skills
 * Description: Slow culture speed from artist population.
 * Conflicts with following:
    * FAST_CULTURE

### Assimilation (ASSIMILATION) - Cost: +3
 * Group: Special
 * Description: Assimilates non-robotic population as own after conquering a planet, while potentially stealing technology in the process.

### Radiation intolerant (TOLERATE_NO_RADIATION) - Cost: -1
 * Group: Radiation
 * Description: Race does not handle radiation well, and is able tolerate only very small levels of radiation on planets.
 * Conflicts with following:
    * TOLERATE_HIGH_RADIATION
    * TOLERATE_EXTREME_RADIATION

### Fast research (FAST_RESEARCH) - Cost: +2
 * Group: Skills
 * Description: Fast research speed from scientist population.
 * Conflicts with following:
    * SLOW_RESEARCH
    * VERY_FAST_RESEARCH

### Weak (WEAK) - Cost: -2
 * Group: Physical
 * Description: Race is weaker than usual. This weakness is negatively impacting it's combat abilities, as well as mining work.
 * Conflicts with following:
    * STRONG

### Natural charm (NATURAL_CHARM) - Cost: +1
 * Group: Physical
 * Description: Naturally charming, others just tend to like individuals of the race, which makes diplomacy easier for the race.
 * Conflicts with following:
    * REPULSIVE
    * DISGUSTING

### Stealthy (STEALTHY) - Cost: +2
 * Group: Skills
 * Description: Natural aptitude towards stealthy movement and actions. Race's ships have 10% cloaking, sharing this trait with their constructors.

### Communal (COMMUNAL) - Cost: +1
 * Group: Community
 * Description: Race is able to tolerate more dense population. Allows growing 2 extra population to planet.
 * Conflicts with following:
    * SOLITARY

### Good war resilience (GOOD_WAR_RESILIENCE) - Cost: +1
 * Group: War resilience
 * Description: Population can sustain war 10 extra star years longer without fatigue.
 * Conflicts with following:
    * EXCELLENT_WAR_RESILIENCE
    * POOR_WAR_RESILIENCE
    * WEAK_WAR_RESILIENCE

### Poor war resilience (POOR_WAR_RESILIENCE) - Cost: -1
 * Group: War resilience
 * Description: Population can sustain war 10 star years less without fatigue.
 * Conflicts with following:
    * GOOD_WAR_RESILIENCE
    * EXCELLENT_WAR_RESILIENCE
    * WEAK_WAR_RESILIENCE

### Limited maximum population growth (LIMITED_GROWTH) - Cost: -1
 * Group: Reproduction
 * Description: Population growth is limited.
 * Conflicts with following:
    * CONSTRUCTED_POP
    * FIXED_GROWTH
    * FAST_GROWTH

### Handy (HANDY) - Cost: +2
 * Group: Skills
 * Description: Whether it is due to anatomy or cognitive abilities, race exhibits unnatural handiness, benefiting production.
 * Conflicts with following:
    * IMPRACTICAL

### Tolerate volcanic temperature (TOLERATE_LAVA) - Cost: +1
 * Group: Temperature
 * Description: Race is able to tolerate volcanic temperature and lava on planets, but cold temperature causes problems.
 * Conflicts with following:
    * TOLERATE_COLD
    * TOLERATE_HOT
    * INTOLERATE_HOT

### Zero gravity being (ZERO_GRAVITY_BEING) - Cost: -3
 * Group: Gravity
 * Description: Race is use to work in zero gravity conditions. Working in low, normal or high gravity is much more challenging. Race has focus living on orbitals.
 * Conflicts with following:
    * HIGH_GRAVITY_BEING
    * LOW_GRAVITY_BEING

### No heirs (NO_HEIRS) - Cost: -1
 * Group: Reproduction
 * Description: Race has unusual birth process, to which it is not possible to apply concept of parental heritage.

### Slow research (SLOW_RESEARCH) - Cost: -2
 * Group: Skills
 * Description: Slow research speed from scientist population.
 * Conflicts with following:
    * FAST_RESEARCH
    * VERY_FAST_RESEARCH

### Spore colonization (SPORE_COLONIZATION) - Cost: +2
 * Group: Special
 * Description: Race spreads only with uncrewed colonize ship which contains seeds to start new life at target planet.

### Excellent war resilience (EXCELLENT_WAR_RESILIENCE) - Cost: +2
 * Group: War resilience
 * Description: Population can sustain war 20 extra star years longer without fatigue.
 * Conflicts with following:
    * GOOD_WAR_RESILIENCE
    * POOR_WAR_RESILIENCE
    * WEAK_WAR_RESILIENCE

### Strong (STRONG) - Cost: +2
 * Group: Physical
 * Description: Unnaturally strong for it's size. Race's troops are more powerful and mining minerals is easier.
 * Conflicts with following:
    * WEAK

