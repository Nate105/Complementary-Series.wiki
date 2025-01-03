**Souls** are a complex new system introduced by Antiquity.

# Souls
Souls themselves are an internal scoreboard which keeps track of how many souls each player has. Souls are not lost on death.

To gain souls, the player must slay mobs with any Echo Artifact as their weapon. The amount of souls gained is calculated by the following equation:
`Math.ceil(deadEntity.getComponent("health").effectiveMax / 20)`.
This means that you will always get at least one soul per killed entity, and every 20 health points the mob has will give you an extra soul. For example, a Zombie will grant 1 soul, while a Warden will grant 25.

If a mob grants you a soul, it will emit a soul particle and whisper on-death.

To check how many souls you have, you must hold an Echo Artifact in your mainhand. The amount of souls you have will the display in your Actionbar.