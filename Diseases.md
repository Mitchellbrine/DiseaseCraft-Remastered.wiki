# Creating a new disease

To create a new disease, you will need to utilize the fulfill the following tags:

| Tag | Raw Type | Default | Description |
| --- | -------- | ------- | ----------- |
| `id` | String  | | The resource name of the disease, which will be used for infecting and learning diseases. |
| `icon` | String | `diseasecraft:virus` | Uses one of the icons either set by the mod or provided in the datapack (will pull from `<namespace>:textures/gui/virus_icons.png`, and each icon is 18x18) |
| `minDuration` | Integer/Long | | The minimum amount of time that the disease can affect the player. |
| `maxDuration` | Integer/Long | | The maximum amount of time that the disease can affect the player. |
| `duration` | Integer/Long | | `Deprecated: will not work if either max or min are used.` Sets both min and max at the same value. |
| `baseImmunity` | Boolean | `false` | Does immunity apply to the base of the disease or simply the variants. |
| `effects` | List<[Effect](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Effects)> | | An array of effects, written as String s, that can be found in the [DFX file](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Effects) |
| `vectors` | List<[Vector](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/wiki/Vectors)> | | An array of vectors, for more information visit the vectors page.|
| `variations` | | N/A | _coming soon_ |

## Annotated example from base mod:

```java
{ 
	"id":"diseasecraft:flu", // ALWAYS include a namespace (e.g., "diseasecraft:"), will not work in the future if you don't.
	"icon":"diseasecraft:virus_blue" // This will select the blue virus for the disease.
	"minDuration":12000, // To calculate this from seconds, multiply seconds by 20 (can be as specific of 1/20th (.05) of a second).
	"maxDuration":24000, // See above, try to make this at least one higher than minimum. Will reduce the min if they are the same.
	"baseImmunity":false, // If true, variants will be ineffective when the disease is learned by the immune system.
	"effects":[ 
		"sneeze", // To find more about creating and using effects, see Effects page.
		"cough",
		"fatigue",
		"vomit",
		"develop-pneumonia"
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

## Available Icons to Use

I have included their FULL resource name, so as not to allow for any confusion with any designs of which you conceive.

| Icon | Resource Name |
| ---- | ------------- |
| ![diseasecraft:virus](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/virus.png) | ```diseasecraft:virus``` |
| ![diseasecraft:virus_blue](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/virus_blue.png) | ```diseasecraft:virus_blue``` |
| ![diseasecraft:virus_yellow](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/virus_yellow.png) | ```diseasecraft:virus_yellow``` |
| ![diseasecraft:virus_red](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/virus_red.png) | ```diseasecraft:virus_red``` |
| ![diseasecraft:snowflake](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/snowflake.png) | ```diseasecraft:snowflake``` |
| ![diseasecraft:lung](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/lung.png) | ```diseasecraft:lung``` |
| ![diseasecraft:full_lung](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/full_lung.png) | ```diseasecraft:full_lung``` |
| ![diseasecraft:filling_lung](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/filling_lung.png) | ```diseasecraft:filling_lung``` |
| ![diseasecraft:green_mosquito](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/green_mosquito.png) | ```diseasecraft:green_mosquito``` |
| ![diseasecraft:yellow_mosquito](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/yellow_mosquito.png) | ```diseasecraft:yellow_mosquito``` |
| ![diseasecraft:broken_bone](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/broken_bone.png) | ```diseasecraft:broken_bone``` |
| ![diseasecraft:broken_sword](https://github.com/Mitchellbrine/DiseaseCraft-Remastered/blob/images/broken_sword.png) | ```diseasecraft:broken_sword``` |