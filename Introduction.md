# KV3 Documentation

> Note: Guide is based on known what works and what doesn't, KV3 isn't documented for public view so please try and not to depend on this guide
> This guide doesn't target bot configuration (Bots memory, skillset) , only the instruction set provided.

## Introduction
KV3 files instructs bots to perform complex procedures that are not possible normally without any need of another assistance tool.
> Note: Do not expect to be able to make bots perform complex actions such as: Boost jumps, Jump throws, Complex strafe actions etc.

A KV3 file is split into the following sections/nodes :

### Combinators
Combinators helps the bot behaviour tree to combine many instructions to be executed in a particular way. These combinators ( `parallel`,  `selector`,  `sequencer`,  `subtree` ) are the key sectors to allow logic flow for the bots to perform actions.
### Decorators
Decorators help to decorate how one or many factors affect how the bot changes its decisions. Depending on the decorator used, it can yield a result back to allow the bot to perform or run away from danger.
### Conditions
With any programming or sub-scripting language, there are conditions. These conditions can be used to alter a bots behaviour into a certain action based on a given `Input Variable`. These conditions are typically `true` conditions, but can be altered to `false` conditions if the `negated` argument is provided.
### Actions
Bots will stand still without Actions. These instructions sets will allow bots to shoot, jump, crouch and reload. Actions to be executed will need to rely on the top 3 nodes in order to run.

## Initial Setup
There are many `kv3` files located where `CSGO` is installed near: `\Counter-Strike Global Offensive\csgo\scripts\ai`. These files are what helps bots perform various strategies or executes in `Guardian Mode Missions`.

Its recommended to not touch the default provided `kv3` files, if you want to experiment with these, its best to create a `folder` in the `\ai` directory.

You'll need to specify the following for a `kv3` to run:

 - A `root` node with at least:
	 - One Bot Configuration `kv3` file (`\ai\deathmatch\bt_config.kv3` is a good one to start with)
	 - At least one `Decorator` or `Action` (Ideally best to use a `Decorator` as first child)

 Here is an example of what one `kv3` may be implemented as:
 > Note: The kv3 encoding tag is important so the source engine knows its targeting CS:GO
 ```
 <!-- kv3 encoding:text:version{e21c7f3c-8a33-41c5-9977-a76d3a32aa0d} format:generic:version{7412167c-06e9-4698-aff2-e63eb59037e7} -->
{
	config = "scripts/ai/deathmatch/bt_config.kv3"
	root =
	{
	   ... 
        }
}
 ```

## Understanding Nodes
The first thing I bumped into is errors, errors - errors. When you approach anything new, its good to start the beginning - but there was no reference to start there. Reading the provided available files are just straight up confusing to anyone who is not welling to put time to learn how the system works - but I paid the price, and you can grab the information for free.

### Knowledge 1: Decorators Only Support One Child
The first issue was `root was not found` when I was playing about. From building a parser, I understand why this message will show despite stating it wasn't found. `Decoractors` can only support 1 child element, this is why we use `Combinators` to apply extra logic to bots. Examine the following:
```
root =
{
	type = decorator_run_once
	max_attempts = 1
	child = 
	{
		type = "action_jump"
        }
}
```
This script will make a bot - only once - to jump for 1 attempt only. Afterwards the bot will stand still as it wasn't told what to do after this behaviour was completed.

Single actions are denoted with curly brackets `{ }`, which states only 1 element/node should be present only. Complexity is added when you look through seeing implements of square brackets `[ ]` for describing nodes.

### Knowledge 2: Curly brackets are different from Square brackets
As we known from `Knowlegde 1`, `{ }` are used to describe a single element. Observe the following:
```
root =
{
	type = decorator_run_once
	max_attempts = 1
	child = 
	{
		{ type = "action_jump" },
		{ type = "action_wait" wait_time_min = 1 wait_time_max = 1},
		{ type = "action_jump" }
        }
}
```
Seems reasonable, right? We're just telling each bot to jump, wait 1 second and jump afterwards. This though, is an error. Remember `{ }` can only support 1 node - we have 3.

Okay then, lets rewrite it as an square instead of curly for the child element:
```
root =
{
	type = decorator_run_once
	max_attempts = 1
	child = 
	[
		{ type = "action_jump" },
		{ type = "action_wait" wait_time_min = 1 wait_time_max = 1},
		{ type = "action_jump" }
        ]
}
```
Excellent! It should work right?  No. We broke the single element rule of argument `child` - Square brackets can only be used on arguments called: `children`.

Okay then magic man - do your magic tricks to solve this one then? Yes:
```
root =
{
	type = decorator_run_once
	max_attempts = 1
	child = 
	{
		type = "sequencer"
		children =
		[
			{ type = "action_jump" },
			{ type = "action_wait" wait_time_min = 1 wait_time_max = 1},
			{ type = "action_jump" }
		]
        }
}
```
Ta-da! The solution was to use a `sequencer` (Combinator) which traverses through each node until meet with a `false` node. Since `Actions` don't yield results, it means all the actions stated in `children` will run as expected.

### Knowledge 3: There is no strict indentation style
There is not strict rule to follow when designing your script, as long as its follows the rulesets provided is the aim adjective. You can follow either: `Allman` or `K&R/Egyptian Brackets`.

#### Allman
This indentation rule states the each bracket should be on its own line, therefor the node structure will be:
```
root = 
{
    ...
}
```
#### K&R / Egyptian Brackets
Another popular choice of indentation which imposes the opposite of what `Allman` requires, this idea states that the bracket should be `in-line`. Therefor, the node structure will be:
```
root = {
    ...
}
```
Either pattern is valid and is up to the scripter which is use.

Nodes don't need to be new lined either, as long as a space is used to separate each argument:

#### New line / Enter Spacing
```
{
    type = "action_equip_weapon"
    weapon = "weapon_ak47"
}
```
#### One Line Spacing
```
{ type = "action_equip_weapon" weapon = "BEST" }
```

### Knowledge 4: Understanding Combinators Conditions
There are 4 combinators available to use: Two are state-driven (`True` (`sequencer`) or `False` (`selector`)), One is branch-driven (`subtree`, reads from another `kv3` for its instruction set), and the other is self-dependent (`parallel`, gets called each script tick).

The most confused ones are the state-driven nodes. Let's evaluate the nodes as if it were a programming language:

### `sequencer` equivalent
```
bool stop = false;

// While we can still iterate though
while(!stop)
{
    // Equip the ak47 for all bots
    bot.EquipWeapon(CSWeapon.AK47)

    // Set the result to true, as we got the weapon equiped
    stop = true;
}

void bot::EquipWeapon(CSWeapon weapon)
{
    // Make the bot entity equip the weapon provided
    bot->EquipWeapon(weapon);
}
```
In this made-up language, its equivalent can be presented as:
```
root = 
{
    type = "sequencer"
    children =
    [
        {
            type = "action_equip_weapon"
            weapon = "weapon_ak47"
        }
    ]
}
```
Once we hit the last node, we stop executing as there is no more pending nodes to rely on a result. Use a `sequencer` if you need logic to run sequentially and stop when one child returns as `False`.
 
Here is another example:

```
// Run if bot needs healing (If below 60 health)
while(bot->NeedsHealing(threshold: 60))
{
    // Get the bot to equip the health shot
    bot->EquipHealthShot();

    // Pause the bot for a few seconds to allow the item to be accessable
    Sleep(min: 1.0, max: 1.0);

    // Then make the bot use the health shot to get health back up
    Bot->PullTrigger(ratio: 1);
}
```
Its equivalent can be presented as:
```
root = 
{
    type = "decorator_need_healing"
    health_threshold = 60
    child =
    {
        type = "sequencer"
        children =
        [
            {
                type = "action_equip_item"
                item = "weapon_healthshot"
            },
            {
                type = "action_wait"
                wait_time_min = 1.0
                wait_time_max = 1.0
            },
            {
                type = "action_pull_trigger"
                ratio = 1
            }
        ]
    }
}
```
This script is from the provided file: `/ai/modules/bt_heal_if_needed.kv3`.

Modules is a folder with already provided behaviours to certain situations, this file allows the bot to gain extra health if below the threshold given (60).

### `selector` equivalent
```
TODO
```