Cold Sweat is currently undergoing a complete back-to-front overhaul to make it more streamlined, fix hacky programming, introduce inter-mod compatibility, and make future development easier. This does unfortunately mean that development on the current version of Cold Sweat has slowed down substantially, but it will all be worth it when the 2.0 update finally drops.

Aside from backend improvements, there are a number of balancing and quality-of-life improvements that have already been implemented in development.  

#### Here is a complete list of my progress on the overhaul/what has been changed:

<code>

- **Reworked how temperature works in its entirety. You, the player, probably won't see much change, but this new system is completely different under the hood**
    - Each thing that can affect your temperature (the biome you're in, the time of day, nearby blocks, etc.) is stored in a list attached to the player. 
    - This is a much more modular approach than the previous hard-coded method, and it also means that it should be easy for other mod developers to add inter- 
         mod compatibility between Cold Sweat and other mods (Serene Seasons, for example). It will also make adding new features on my end easier in the future, too!

- **Re-implemented the ambient temperature gauge (the one beside the hotbar)**
    - It's been redesigned to work with the new temperature system
    - This one is functionally identical to the current one, but I don't have any fancy overlays added yet, so it's just plain text
    - The ambient temperature gauge might not stick around forever, though, for balancing reasons I will disclose later.

- **Re-added ambient temperature affecting body temperature**
    - This is about the same as it was before. The area that is sampled is slightly larger but the same number of samples are made
- **Re-added time of day affecting body temperature**
    - This is exactly the same as it was before. Deserts (biomes tagged with HOT and SANDY) still experience more drastic temperature swings
- Weather now affects temperature
    - Temperature is normal when it's sunny, colder when it's raining, and even colder when it's snowing
- **Re-added the Boiler**
    - Most of the functionality is the same, but there are some small changes:
        - The boiler no longer consumes fuel when it is not actively heating up a Waterskin
        - The total fuel capacity is less, and fuel items are proportionally worth less fuel
        - The items that the boiler recognizes as fuel, as well as their fuel values, can be configured via config files
        - These changes will also be applied to the Ice Box when it is finished
- **Damage done by having a critical body temp now scales with difficulty**
- **Re-added Waterskins**
    - When you fill them, their initial temperature is now based on the tempearture of the biome that the water is from
    - Filled Waterskins are in your hotbar will slowly cool/warm you, but they will also slowly lose their potency
        - Filled Waterskins in your main inventory do not do this
    - More smart with how they are placed in the inventory when you fill/empty them (namely, they will try to stay in your hand or stack when possible)
- **Re-added the "steve-head' temperature gauge**
    - It now has additional animations and stages for more precision
    - Fine-tuned some of the textures for consistency/clarity
    - Its position on-screen will be able to be changed in the future
</code>