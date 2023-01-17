## Development Tasks

<details>
<summary><b> TODO </b></summary>

* Track data for number of blocks mined? pickaxes used?

</details>
<details>
<summary><b> DONE </b></summary>

* Convert the coroutine checks to a function? maybe nah
* Move iterators and item rearrange logic into separate module.
* Need to build staircase and walls if enabled.
* Load data from config file (and generate one if not found).
* Dynamically compute energyLevelMin?
* Support for generators?
* Do not stock building blocks if we are not building anything
* Cache state to file and prompt to pick up at that point so some state is remembered during sudden program halt.
* Config option to use generators only, ignore any chargers. also should have robot wait for energy to fill completely at start.
* Show robot status with setLightColor().

</details>
<details>
<summary><b> TO TEST </b></summary>

</details>
<details>
<summary><b> ISSUES </b></summary>

</details>

## Potential Problems

* Items that the robot is instructed to keep in inventory (blocks for building, tools, etc) that have unique NBT tags. Items with NBT are not handled well in general, because OC provides only limited support for these.
* Tools that have durability values but don't record this in the damage metadata (for example, the tool may store durability in NBT tags).
* Tools must all be strong enough to mine blocks in the way.
* Tinker's tools? These show durability values where a zero means the tool is broken. To handle them, just set toolHealthMin to zero.
  * Small correction: a wooden pickaxe (and possibly other self-healing tools) sometimes breaks at 1 durability. To be safe, set toolHealthMin a bit above zero.

## Future Work

* Option for 3 x 3 mining tools? this could be tricky to make sure all of the blocks get mined, might require a geolyzer to scan area.
* Currently all mining tools are considered the same, but we could use specific tools depending on the material to dig (shovels and axes). an easy solution is to always use multi-purpose tools like a paxel or AIOT, but these are provided by other mods. other options could be predicting the tool to use based on a geolyzer hardness scan, or measure the time taken to mine a block and decide if another tool should be attempted.
* We could get a bit more speed by suppressing some of the durability checks done in Miner:forceSwing(). for example, if lastToolDurability > toolDurabilityReturn * 2.0 then count every toolHealthReturn ticks before sampling the durability.
* The CrashHandler is far from perfect, and has required that a lot of functionality be replaced with ugly state machines. maybe there is a better way to implement this? it seems like a general problem of caching the current program state (call stack and everything) and returning to this later.
