# Creating a new disease

To create a new disease, you will need to utilize the fulfill the following tags:

| Tag | Raw Type | Default | Description |
| --- | -------- | ------- | ----------- |
| `id` | String  | | The resource name of the disease, which will be used for infecting and learning diseases. |
| `minDuration` | Integer/Long | | The minimum amount of time that the disease can affect the player. |
| `maxDuration` | Integer/Long | | The maximum amount of time that the disease can affect the player. |
| `duration` | Integer/Long | | `Deprecated: will not work if either max or min are used.` Sets both min and max at the same value. |
| `baseImmunity` | Boolean | 'false' | Does immunity apply to the base of the disease or simply the variants. |
| `effects` | List<[Effect](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Effects)> | | An array of effects, written as String s, that can be found in the [DFX file](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Effects) |
| `vectors` | List<[Vector](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Vectors)> | | An array of vectors, for more information visit the vectors page.|

## Annotated example from base mod:

```java
{ 
	"id":"diseasecraft:flu", // ALWAYS include a namespace (e.g., "diseasecraft:"), will not work in the future if you don't.
	"minDuration":12000, // To calculate this from seconds, multiply seconds by 20 (can be as specific of 1/20th (.05) of a second).
	"maxDuration":24000, // See above, try to make this at least one higher than minimum. Will reduce the min if they are the same.
	"baseImmunity":false, // If true, variants will be ineffective when the disease is learned by the immune system.
	"effects":[ 
		"sneeze", // To find more about creating and using effects, see Effects page.
		"cough",
		"fatigue"
	],
	"vectors": [
		{ 
			"type":"diseasecraft:entity_aabb", // To find more about creating and using vectors, see Vectors page.
			"heap":"minecraft:pig",
			"weight":3
		},
		{ 
			"type":"diseasecraft:entity_aabb",
			"heap":"minecraft:chicken",
			"weight":1
		}
	]
}
```