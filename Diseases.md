# Creating a new disease

To create a new disease, you will need to utilize the fulfill the following tags:

| Tag | Raw Type | Default | Description |
| --- | -------- | ------- | ----------- |
| `id` | String  | | |
| `minDuration` | Integer/Long | | |
| `maxDuration` | Integer/Long | | |
| `duration` | Integer/Long | | `Deprecated: will not work if either max or min are used.` |
| `baseImmunity` | Boolean | | |
| `effects` | List<[Effect](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Effects)> | | |
| `vectors` | List<[Vector](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Vectors)> | | |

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