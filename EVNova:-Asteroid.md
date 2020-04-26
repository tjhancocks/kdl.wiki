## Asteroid Type Definition

| Aspect | |
| --- | --- |
| Scenario/Game | EV Nova |
| KDL Type Name | Asteroid |
| Resource Type | `röid` |

### About
Nova supports up to 16 asteroid types, each of which can have its own special properties. `röid` resources 128-143 store the attributes for each asteroid type.

### Assertions
The resource ID must be between 128 and 143.

### Fields

| Field | Type | Default Value | Purpose |
| --- | --- | --- | --- |
| Strength | Integer | | The strength of this asteroid type - this is equivalent to armour values for ships. |
| SpinRate | Integer | | The frame advance rate of this asteroid type. A value of 100 is 30 frames per second (quite fast) - lower numbers are slower. |
| YieldType | Junk Resource ID | | Defines what the resource-boxes which are ejected from this asteroid type will contain<br/><ul><li>0-5 This type of standard cargo.</li><li>1000-1127 This type of `jünk` resource.</li></ul> Available Symbols <ul><li>Food</li><li>Industrial</li><li>MedicalSupplies</li><li>LuxuryGoods</li><li>Metal</li><li>Equipment</li></ul>|
| YieldQty | Integer | | The average resource yield of this type of asteroid. Zero will cause asteroids of this type to not spit out any resource-boxes when destroyed; values of one or more will cause the asteroids to spit out approximately that number of resource-boxes (+/- 50%) when destroyed. Each resource-box is worth 1 unit of whatever cargo is defined in the YieldType field to be granted when a scoop-equipped ship runs over it. |
| Particles | Integer, Color | | The number of particles that are thrown off when an asteroid of this type is destroyed, and the color of the particles, encoded the same as HTML colours. (00RRGGBB)|
| FragmentType | Asteroid Resource ID | `#-1` | Asteroids can break up into some number of sub-asteroids when destroyed. If both of these fields are used, Nova will randomly pick between them for each sub-asteroid that is created. If only one is used, all sub-asteroids will be of that type.<br/><br/>This field can be repeated twice.|
| FragmentCount | Integer | `0` | The average number of sub-asteroids (+/- 50%) to be generated when an asteroid of this type is destroyed (zero for none). |
| ExplosionType | Range<-1, 1063> | | Type of explosion to show (0-63) when an asteroid of this type is destroyed. You can also add 1000 to the value of this field in the same manner as the ExplodeType field in the wëap resource. Set to -1 to not show any explosion. <br/><br/> Available Symbols<ul><li>NoExplosion</li></ul>|
| Mass | Integer | | Mass of this asteroid type (used when weapons hit asteroids). |

### Example Asteroid

```kdl
declare Asteroid {
    new(#128, "Large Example Asteroid") {
        Strength = 50;
        SpinRate = 10;
        YieldType = MedicalSupplies;
        YieldQty = 2;
        Particles = 5 0xFF0000;
        ExplosionType = 0;
        Mass = 10;
    };
};
```