# SOMEWHERE IN MEMENTOS...

***

_$ grep "4792" /var/log/auth.log_

Accepted password for Damien.Knight from 10.0.2.2 port 4792 ssh2_

_sshd[12545]: reverse mapping checking getaddrinfo for 10.0.2.2.commspeed.net [10.0.2.2] failed - POSSIBLE BREAK-IN ATTEMPT!_

_sshd[12545]: Received disconnect from 10.0.2.2: 11: Authentication Failure: Please Contact Your Department's System Administrator. [preauth]_

**// [???] How... unexpected. Perhaps Mr. Knight has a knack for security after all... Let's see if he forgot to lock his back door...**

_openvpn -config client.ovpn -auth-user-pass -auth-retry interact_

_$ ftp FATHER@LOCALHOST_

_Status: Connecting to 10.0.2.2 port 21_

_Status: Please Authenticate: " or ""="_

_230 Login successful._

**// [???] Tsk, Tsk. Damien, it appears that you should have fired your database manager years ago. Now let's get what I came here for.**

_Remote system type is UNIX._

_Using binary mode to transfer files._

_ftp> cd projects_

_250 Directory succesfully changed_

_lcd /ATLAS/PROJECTS/_

_ls -l_

|ATLAS MACRTOTECHNOLOGY INTRANET |
| ------------- |
|Cybernetics|
|Project_Mammoth| 
|Government_Contracts| 
|Cadillac_i3_Clarity|
|AtlasSpace|
|iHeart_(Directory has moved to /defunct)|
|V.13_S&D_Tactical Support|
|TALON_v.3.1|
|MQ-15|
|FATHER_SEC_PATCH_8.2|

_rm FATHER_SEC_PATCH_8.2_

_280 file successfully deleted_

_mget *.*_

_local: file remote: [Cybernetics], [Project_Mammoth], [Government_Contracts], [AtlasSpace], [V.13_S&D_Tactical Support], [TALON_v.3.1], [MQ-15]_

_200 PORT command successful. Consider using PASV._

_150 Opening BINARY mode data connection for file (1.374.390.350.998 bytes)._

_226 File send OK._

_1.374.390.350.998 bytes received in 30.83 secs (4230 MB/s)._

_$ cd /root/audit_

_250 Directory succesfully changed_

_sudo rm Latest.log_

_280 file successfully deleted_

_exit_

_221 Goodbye_

**// [???] Now let's take a peek at what you've been hiding from us, Mr. Knight...**

***

# CYBERNETICS 
**PROJECT ID: B80E71BI**

**PROJECT TITLE: CYBERNETICS: AN ANALYSIS OF INTERPERSONAL EVOLUTION**

**PROJECT MANAGER: DR. JASPER CALLAHAN, MD.**

**DIRECTORS: ATLAS MACROTECHNOLOGY & ARGO LABORATORIES**


Cybernetics is the study of control and regulatory systems, both
mechanical and organic. It most frequently refers to the technological
augmentation or replacement of body parts. Despite initial enthusiasm and prospect, 
it has largely been replaced with bioengineering as a medical procedure, as it is more
efficient to replace an organ with an exact copy of that organ than
with something obviously unnatural. However, the idea of biohacking
to improve human physical capabilities continues to appear
in the desires of many.  

***

**Ability Enhancement.** Cybernetics allow their bearers to transcend
normal physical limitations. As such, augmentations that increase
ability scores also increase the maximum for that ability
score by an equal amount.

**Placement.** While any number of modifications can be made to
a given body part (smaller augmentations becoming subsystems of
larger ones), the more you add to the same location, the less likely
said modification will be invisible to the untrained eye. A simple
modification may allow flawless integration
with the organic body, but as more are added, it may be impossible
to avoid attention.

**Electromagnetism.** 
Cybernetics will fail to operate efficiently while in close proximity to electromagnetic interference.
It is recommended that you purchase electromagnetic shielding as soon as possible as to not jeopardize the life expectancy of your ATLAS device.

**Side Effects** Applying cybernetics always involves some form
of surgery; as a result, cyborgs may suffer from cyber-psychosis, the excessive use of cyberization,
resulting in reduced empathy (disadvantage on certain Wisdom
and Charisma checks). (Damien Knight commented: "Scrap this.")

## ENHANCEMENTS

**Adrenaline Regulator**
A painful procedure, this mesh is interlaced through your muscles
to significantly improve your physical attributes.
**Property.** You gain a +2 bonus to Dexterity.
**Special.** You can purchase this bonus two additional times,
though each additional weave costs five times as much as the previous
one purchased.

**Artificial Mutation**
You are no longer inconspicuous. This freakish mod is reserved for
those people willing to sacrifice their very humanity for an advantage
in the task at hand. You have been implanted with mounting
hardware, allowing for additional limbs. You can have either an
extra set of arms or an extra set of legs (or both if you purchase this
add-on twice). [Damien Knight commented: "Send this to PR for a rework."]

**Property (Arms).** An extra set of arms can provide a brace for
weapons and give you advantage with grapple checks.

**Property (Legs).** An extra set of legs gives you advantage
against being knocked prone and your speed increases by 5 feet.B

**Biofort**
The bio fort enhances or replaces major internal organs like your
liver, stomach, and heart.
**Property.** You gain a +2 bonus to Constitution. You are also
immune to poison.
**Special.** You can purchase this bonus two additional times,
though each additional biofort costs five times as much as the previous
one purchased.

**Boosted Lungs**
Synthetic lungs can store oxygen while also improving the efficiency
of natural breathing. These can be used as a replacement or as
an additional organ.
**Property.** You can hold your breath for twenty minutes.

**Boosterware** [Damien Knight commented: "Let's have marketing run a focus group on this name."]
This batch of neural implants relay information from various sensors
to improve response time.
**Property.** You gain a +2 bonus to Initiative and a +2 bonus with
Dexterity saving throws.

**Claws**
You can extend razor-sharp blades from your fingers.
**Property.** You can extend or retract your claws with a bonus
action. If your unarmed melee damage is less than 1d10, it becomes
1d10. If it is 1d10 or higher, it increases by 1 step (1d10 >
1d12 > 2d6 > 2d8 > 2d10 > 2d12).

**Concealed Holster**
Your leg opens a miniature chamber on which you can conceal a
single one-handed small arm weighing 2 lb. or less. Removing it
only takes a bonus action. [Damien Knight commented: "CC Legal on this doc, need to make sure the MPD, LLC. Makes an exception for this product."]

**Cyberlink**
A cyberlink is a typical early brain implant that allows a user to
record memories for perfect playback. It also permits accessing the
internet without a computer.
**Property.** You have advantage with any checks to recall
memory or lore.

**Deployable Shield**
Your forearm opens up to block incoming fire. You must have an
arm free to use this feature.
**Property.** As a bonus action, one free arm turns into a shield,
granting a +1 bonus to AC.

**Detachable Limb**
This limb is easily removed or swapped.
**Property.** You must select which already cybernetic limb can
be removed, which can only be an arm or a leg. You can detach the
limb as a reaction to a grapple or as a bonus action on your turn.
The grapple ends, but you lose the limb as a result. It takes an
action to reattach.

**Digitigrade**
This replacement for both legs allows them to be reconfigured into
a springy, multi-jointed form. The extra joint locks in place during
normal use, so you don’t look weird wearing shorts. These joints
hold massive amounts of conserved kinetic energy.
**Property.** You automatically subtract 50 feet from any fall. You
also double the distance of any jump. Your speed increases by 5
feet. You also have advantage on Dexterity (Stealth) checks that
rely on moving silently.

**Empathy Chip**
An empathy chip uses a combination of olfactory and visual inputs
to allow you to communicate easier with those around you. You
know what to say and how to say it.
**Property.** You gain a +2 bonus to Charisma.
**Special.** You can purchase this bonus two additional times,
though each additional empathy chip costs five times as much as
the previous one purchased.

**Eyeshine**
The Tapetum Lucidum-2 replicates the nightvision of predatory
animals. This can be unnerving to people who catch the glint from
your eyes.
**Property.** You have superior vision in dark and dim conditions.
You can see in dim light within 60 feet of you as if it were bright
light, and in darkness as if it were dim light. You can’t discern color
in darkness, only shades of gray. [Damien Knight commented: "Too technical, work with the interns to make something that will sell, not scare!"]

**Fashionware**
Not one upgrade but a variety, fashionwear encompasses dozens of
aesthetic cybernetics with little no functional value. Each one can
accomplish something unique. Here are some examples: Color/
shape changing tattoo, color-shifting eyes, color-changing skin tint,
color-shifting hair, or length changing hair. [Damien Knight commented: "Love it!"]

**Feign Implant**
You can appear entirely dead for both observers and under examination.
Property. As an action, you fall prone and are unconscious. Vital
signs vanish. The pulse is masked. The brain is placed on lowpower
mode. All pain receptors are shut off. The brain runs on
minimum power and re-circulates an internal air supply on low
consumption to prevent notable breathing. You appear dead.
This effect can last for a full hour until it reactivates to save the brain
from permanent damage. Only a full physical examination by a
professional can reveal the truth. Once reactivated, you cannot use
this modification again until you finish a long rest.
This implant can also be used to induce a medical coma until
you have time to be treated. As a reaction to being reduced to 0 hit
points or making a death save, you can activate the system. You do
not have to make death saves for the duration of the effect – however,
any failed saves still count when you wake up.

**Filtration System**
Not one but several implants across the body that replicates the
effect of a gas mask without being required to wear one.
**Property.** You gain resistance to poison as well as advantage to
any saving throws against the poisoned condition. [Damien Knight commented: "Let's give these to Lower City, maybe they will stop asking for water clean subsidies."]

**Flash Caps**
Replacing your eyes, flash caps can still appear like your eyes, but a
close inspection reveals their mechanical nature. They suppress
radical changes in lighting, which could cause damage to one's
eyes.

**Flashcaps**
Replacing your eyes, flash caps can still appear like your eyes, but a
close inspection reveals their mechanical nature. They suppress
radical changes in lighting, which could cause damage to one's
eyes.
**Property.** You cannot be blinded or disadvantaged from exposure
to light.

**Focused Skill Implant**
This broad category covers any cybernetic device design to improve
one’s skill. These can include any of the following: Your
fingers open up to reveal smaller manipulators that can extend up
to one foot and accomplish tasks requiring a deft and tiny hand;
you gain aesthetic modifications to appear more attractive; your
body is laced with muscle reinforcements to improve stamina; your
visual cortex is enhanced to provide vital information regarding the
world around you. The end result is a pronounced improvement
with one skill.
**Property.** Select one skill when you gain this cybernetic; you
add double your proficiency modifier to checks with that skill.

**Gills**
These are placed either along your neck or along your torso and
allow you to breathe underwater.

**Implanted Computer**
Your memory and skills are digitized within a computer implant.
**Property.** You gain a +2 bonus to Intelligence.
**Special.** You can purchase this bonus two additional times,
though each additional weave costs five times as much as the previous
one purchased.

**Knowledge Chip**
Implanted Knowledge still remains the most popular cybernetic
implant, more than any physical augmentation on the market.
Property. You gain any one skill or tool proficiency or gain one
language you can read and write in.

**Language Translator**
This brain implant will translate all languages you hear or read into
one you already know. It has difficulty with slang and idiomatic
expressions or languages without a sizeable lexicon; you cannot
benefit from bonuses or advantage on Charisma checks related to
non-routine communication.

**Lightning Fists**
This modification places metal caps on the knuckles.
**Property.** Your unarmed melee attacks gain the Pincher property,
and you can turn any amount of your unarmed damage to
lightning damage.

**Linear Frame**
Nearly your entire body is replaced with a prosthetic, with only 5 to
45 percent of your original organic form remaining. This new body
can look like anything, though most do not stray too far from a binocular/
bipedal/upright configuration. The number of configurations
is virtually limitless. When you purchase a linear frame, select
one of the following.

**Alpha.** Your Constitution score increases by 4, as does your
maximum for that score. All forced movement is halved. You gain
+10 hit points +1 additional hit point per character level in addition
to normal level rewards. When you finish a long rest and ingest
some food and drink, you remove two levels of exhaustion. Your
speed is reduced by 5 feet. If an attack knocks you prone without
inflicting another effect, which makes falling unavoidable (like
being incapacitated), you can choose to ignore being knocked
prone.

**Beta.** Your Strength score increases by 4, as does your maximum
for that score. You are still a Medium-sized creature but cannot
fit in any advanced armor. You gain +25 hit points plus 1 hit
point for every character level. You have advantage with Strength
ability checks, and you gain a +2 bonus to melee damage rolls but
not melee attacks.

**Delta.** Your Dexterity score increases by 4, as does your maximum
for that score. You have advantage with Dexterity saving
throws and ability checks. Your base walking speed increases by 5
feet.

**Muscle Weave**
A painful procedure, this mesh is interlaced through your muscles
to significantly improve your physical attributes.
**Property.** You gain a +2 bonus to Strength.
**Special.** You can purchase this bonus two additional times,
though each additional weave costs five times as much as the previous
one purchased.

**Nanite Injection**
This implant distributed and maintains a small army of moleculesized
robots to quickly repair injuries.
**Surge.** When you finish a long rest, you recover lost hit points
equal to your Constitution score.
**Regeneration.** When you roll a Hit Die to recover hit points,
you recover 1 additional hit point.

**Nasal Filter**
A basic implant, a filter is implanted deep in the skull and does not
affect the visual appearance of your face.
**Property.** You are immune to inhaled gas effects and any poisons
you need to inhale.

**Pain Implant**
Your body still suffers damage—you are just able to ignore the
effects.
**Property.** You gain +10 hit points.
**Special.** You can purchase this bonus two additional times,
though each additional amplification costs five times as much as
the previous one purchased. With two implants, you have advantage
on Constitution saves to maintain concentration. With
three, you have advantage on all Constitution saves.

**Palm Anchors**
Hand-installed gravity pads and magnetic hooks bestow a climb
speed of 20 feet.

**Power Arms**
One or more arms are replaced with cybernetic enhancements
equipped with powerful synthetic muscles.
**Property.** Unarmed melee damage using your arms increase by
one step (1 > 1d4 > 1d6 > 1d8 > 1d10 > 1d12 > 2d6 > 2d8 > 2d10).
Replace two arms to increase unarmed melee damage by two
steps.

**Power Eyes**
Your eyes now come equipped with an inbuilt 500x optical zoom,
which may or may not result in lenses extending from your head.
**Property.** You do not have disadvantage on attack rolls past
normal range.

**Radar Implant**
This implant is more than just giving you eyes on the back of your
head—it enables you to see what most people cannot.
**Property.** Your Passive Perception increases by 5.

**Radio Communicator**
A brain implant with a cellular transmitter allows you to communicate
with anyone else in signal range.
**Property.** As a free action, you can communicate with anyone
with a similar implant or any kind of communication device.

**Remote Link**
This brain implant allows you to remotely control a machine you
own, which can include a robot, a car, or a weapon system.
**Property.** You are considered occupying the same space as the
machine you are controlling. Each link comes with a controller, so
you can only control one item at a time with one link, though you
can possess multiple links. Using the item still requires the same
action as if you were controlling the item manually.

**Sensor Amplification**
A combination of visual and auditory upgrades, sensor amplifications
boost spatial awareness and improve overall sensory input.
**Property.** You gain a +2 bonus to Wisdom.
**Special.** You can purchase this bonus two additional times,
though each additional amplification costs five times as much as
the previous one purchased.

**Speed Legs**
Lighter materials, stronger muscle fibers, and tendons with powerful
elastic recoil offer incredible speed when needed.
**Property.** You gain a +10 ft. bonus to speed.

**Thick Hide**
Your skin is rough to the touch, and you no longer grow hair. Your
skin was not replaced but rather heavily fortified.
**Property.** You gain a natural AC of 15 + your Dexterity modifier.

**Vox Box**
The vox box allows you to imitate another subject's voice entirely,
although it doesn’t help mimic their mannerisms. You must have
heard the other voice clearly to be able to imitate it, and you can
keep up to three voice patterns in your memory at any one time
(not including your own).
**Property.** You can replicate the voice of someone you have
heard perfectly. You have advantage on Charisma (Deception or
Performance) checks to pass yourself off as that person by voice.

**Weapon Mount**
You gain a subcutaneous weapon embedded in your body, usually
in a prosthetic forearm or hand. The weapon extends is visible
when in use. This can either be a firearm or a blade (pick one).
**Property (Blade).** You can implant any one-handed melee
weapon (within reason). The weapon is concealed in the limb, but
the limb’s purpose is evident if the limb is exposed. Each limb can
only contain one weapon.
**Property (Firearm).** You can implant any one-handed or nonheavy
two-handed small arm under your skin. You cannot be disarmed.
Reloading a clip takes an action, and you cannot make the
reloading sequence any faster. Extending or retracting the weapon
takes no action. Each limb can only contain one weapon. The
weapon is concealed in the limb, but the limb’s purpose is evident
if the limb is exposed.

**Webbeo** [Damien Knight commented: "This sounds like a slur, change it."]
Your hands and feet are not permanently webbed—they only unfurl
when you need it.
**Property.** You gain a swim speed of 30 feet.