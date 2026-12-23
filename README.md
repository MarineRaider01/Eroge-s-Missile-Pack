# ErogeWeaponPack — Nuclear Option "Realistic" Missile Weapon Pack

**3A Production: AI Code, AI Art, AI Text**  
**Version 0.1.3**

---

> **Multiplayer:** Multiplayer compatibility of this pack requires self-testing; full synchronization is not guaranteed.  
> If you encounter issues (missile desync, explosion not showing, etc.), please report to the author for fixes in future updates.

---

## Installation

1. **Dependencies:** BepInEx 5 + Blueprinter 2.0.0 (usually already present if you have other Blueprinter mods installed).  
   - BepInEx 5: [https://docs.google.com/document/d/16aRWcrkt89YEn9_THwe9Fxo7AYPLE9SYSab_Y929dvE](https://docs.google.com/document/d/16aRWcrkt89YEn9_THwe9Fxo7AYPLE9SYSab_Y929dvE)  
   - Blueprinter: [https://github.com/nikkorap/NOBlueprinter-Releases/releases/latest](https://github.com/nikkorap/NOBlueprinter-Releases/releases/latest)

2. Place `ErogeWeaponPack.dll` into:  
   `<GameDirectory>\BepInEx\plugins\`

3. If you have previously downloaded my standalone missile mods, please delete all old missile mod files first (old versions of `agm84h.dll` / `yj18.dll` / `yj20.dll` / `PL15MissileMod.dll` / `PL17MissileMod.dll` / `shahed136.dll` and their corresponding `.nobp` files).  
   This pack is a single file; leftover old files may cause conflicts.

4. Launch the game and check the hangar.

---

## Uninstallation

Delete `ErogeWeaponPack.dll` only; save files are unaffected.

---

## Overview
## New: Weapon Categorization Feature
Too many missile mods? EWP includes a built-in missile categorization feature that can be toggled via a button on the hangar interface to avoid conflicts with other UI mods that handle categorization.

## Current weapons:
AGM-84H SLAM-ER
Long-range cruise attack weapon with enemy air defense evasion capabilities.

AIM-174B
Large long-range interceptor suitable for engaging high-value aerial targets at long distances.

CM-401
Approaches targets on a ballistic trajectory and performs terminal maneuvers to attack surface vessels.

PL-10
High-agility short-range air-to-air missile suited for close-quarters dogfights.

PL-15E
Long-range air-to-air missile using a lofted trajectory while retaining terminal acceleration capability.

PL-16E
Removes mid-body fins for internal weapons bay carriage and long-range interception.

PL-17E
Ultra-long-range air-to-air missile suited for intercepting large aerial targets such as AWACS aircraft.

Shahed-136
Propeller-driven one-way attack UAV suited for low-cost, long-range ground strikes.

YJ-12
Heavy supersonic anti-ship missile approaching vessels via high-speed penetration.

YJ-17
High-speed strike weapon whose flight model rolls in coordination with turns.

YJ-18E
Conserves energy during cruise and switches to a high-speed sprint in the terminal phase.

YJ-19
Two-stage long-range strike weapon; its second-stage warhead can fly level, roll, and maneuver in the terminal phase.

YJ-20A TNBM
Nuclear-warhead variant of the YJ-20 family, using the base game's tactical nuclear weapon mechanics.

YJ-20 ASBM
Uses a high-altitude trajectory and terminal dive, with horizontal maneuvering when approaching the target.

YJ-91
Uses an updated model and base-game anti-radiation mechanics to suppress radiating radars.

RBS-15
Subsonic cruise missile capable of low-altitude attacks against ships and land targets.

GTX-690
Easter-egg nuclear weapon shaped like a graphics card, featuring a spinning propeller in flight.

ASN4G
Cruises at low altitude around Mach 4 with a range of about 150 km and performs horizontal evasive maneuvers in the terminal phase.

Stratus RS
Supersonic cruise strike weapon featuring two-stage engine visual effects.

YJ-15E
Compact supersonic anti-ship missile with two-stage propulsion effects.

PJ-10 BrahMos
Heavy supersonic cruise missile capable of attacking large surface targets.

P-270 Moskit
High-speed anti-ship missile suited for assaulting surface vessels.

P-500 Bazalt
Large long-range anti-ship missile attacking large vessels with a heavy warhead.

AGM-158 JASSM
Main wings and vertical stabilizers deploy after release; retains AGM-84H air defense evasion during cruise.

PL-5EII
Uses a short-burn, high-thrust motor for rapid acceleration after close-range launch.

PL-8B
Short-range dogfight missile suited for tracking turning enemy aircraft.

PL-11
Medium-range semi-active radar missile requiring continuous target tracking support from the launch aircraft's radar.

PL-12A
Medium-range active radar missile reusing the base-game AAM-29 pylon and audio-visual effects.

KD-88
Uses base-game electro-optical ground-cruise mechanics and deploys flight surfaces after release.

LS-6 250
250 kg-class unpowered glide bomb that deploys main wings after release.

LS-6 500
500 kg-class unpowered glide bomb with a larger warhead than the light variant.

AIM-9B
Early infrared dogfight missile with limited turning capability and high susceptibility to flares.

AIM-9M
Improved short-range air-to-air missile with better flare resistance than early Sidewinders.

AIM-54C
Heavy long-range interceptor suited for engaging large targets at long distances.

AIM-120B
Versatile active radar missile suited for medium-range air combat.

AIM-120C-5
Compact control surfaces supporting multi-rack carriage in various fighter weapons bays.

AIM-7M
Medium-range semi-active radar missile; guidance is affected if the launch aircraft turns off its radar.

GB6A Cluster
Cruises under power to the target area and releases 12 base-game GS25 submunitions in the terminal phase.

GB6B Penetrating Warhead
Shares its airframe with the cluster variant, using a single penetrating warhead and delay fuze.

GBU-39 SDB
Small folding-wing glide bomb supporting various quad racks.

GBU-12 Paveway II
Lightweight laser-guided bomb suited for attacking laser-designated point targets.

GBU-24 Paveway III
Heavy laser-guided bomb suited for striking hardened ground facilities.

R-60M
Compact airframe suited for close-range pursuit and multi-rack carriage.

R-24T
Attacks medium-range targets via infrared homing without requiring continuous illumination from the launch aircraft.

R-27ET
Extended-range propulsion suited for pursuing high-heat-signature targets from farther away.

R-73
Excels at high-G turns, suited for close-quarters dogfighting.

PL-2
Early short-range dogfight missile suited for tail-chase attacks against aircraft with strong heat signatures.

R-24R
Unlike the infrared R-24T, requires launch-aircraft radar support during engagement.

R-27R
Standard-range radar variant suited for head-on interception under continuous tracking.

R-27ER
Enhanced propulsion over the R-27R, enabling intercepts from longer ranges.

R-77-1
Medium-to-long-range air combat weapon relying on autonomous onboard radar tracking in the terminal phase.

Kh-25ML
Semi-active laser-guided tactical missile suited for striking vehicles and ground facilities.

Kh-29T
High-yield electro-optical guided air-to-ground missile suited for hardened targets.

Kh-38ML
Laser-guided multipurpose missile suited for ground targets under continuous illumination.

Kh-38MT
Uses electro-optical lock-on for autonomous ground-target tracking after launch.

Kh-59
Uses staged propulsion and folding wings, suited for standoff ground strikes.

KAB-500L
Uses base-game laser homing mechanics, requiring continuous target illumination.

KAB-500Kr
Attacks ground targets via electro-optical lock-on without requiring continuous laser illumination.

KAB-1500L
High-yield laser-guided bomb suited for large fixed targets.

UPAB-1500B
Large unpowered guided bomb suited for long-range strikes against hardened targets.

AIM-120D
Uses a long-range lofted trajectory with 50% longer burn time than the C-5 and longer terminal active lock-on range.

AIM-9X
High-agility infrared dogfight missile suited for rapid close-range engagements.

AS-30L
Guided by a laser spot for precision strikes against ground point targets.

AS-37 ARMAT
Targets enemy radar emitters, suited for suppression of enemy air defenses (SEAD).

AASM 250 HAMMER
Uses SBU-38 appearance and PAB-250 guidance while retaining short-burn rocket boost.

SPICE 250
Lightweight electro-optical glide munition suited for multi-rack ripple releases.

SPICE 1000
Medium-weight electro-optical glide munition balancing carriage count and single-shot lethality.

SPICE 2000
Heavy electro-optical glide munition suited for attacking large ground facilities.

Spike-ER
Attack-helicopter-specific electro-optical anti-armor missile supporting internal and external quad racks.

Spike NLOS
Longer range than the extended-range variant, deploying flight surfaces after release for long-range attack-helicopter ground strikes.

AGR-18 Lynchpin AA
7 rounds per single pod or 21 per triple pod, with infrared homing and proximity fuze for intercepting drone swarms.

AGR-24 Kingpin AA
4 rounds per single pod or 12 per triple pod, using a larger warhead to intercept targets such as cruise missiles.

Yasser
Heavy semi-active laser-guided rocket requiring continuous target illumination during attack.

Sedjeel
Heavy semi-active radar air-to-air missile requiring sustained radar support from the launch aircraft.

MICA-EM
Lighter airframe with high agility, balancing medium-range interception and close-range engagement.

AIM-132 ASRAAM
Emphasizes rapid engagement with strong flare resistance.

TY-90
Helicopter-specific with jam resistance matching the PL-10; attack helicopters can carry quad racks internally and externally.

IRIS-T
Balances high-G turns and countermeasure resistance for close-range dogfighting.

GBU-53/B SDB II
Lightweight electro-optical glide bomb with folding wings and a unitary warhead.

Python-5
Strong countermeasure resistance suited for tracking maneuvering targets.

Kh-59MK2
Reuses the base-game ALM-C450 electro-optical cruise mechanics with a unitary warhead.

ASM-3
High-speed two-stage anti-ship missile entering terminal tracking early to accommodate higher speed.

AGM-88G AARGM-ER
Longer in-game target selection range than the HARM C variant.

LD-10
Lightweight anti-radiation missile reusing the PL-12A model, suited for tactical SEAD.

CM-102
Medium-range anti-radiation missile capable of engaging active radars from longer distances.

Kh-58UShK
Heavy anti-radiation missile deploying flight surfaces after release.

Brimstone
Fixed-wing electro-optical air-to-ground missile in triple racks, suited for sequential vehicle attacks.

Delilah
Lightweight powered cruise missile using electro-optical guidance to attack ground targets.

AAM-3
Lightweight infrared dogfight missile suited for close-range fighter self-defense.

AAM-4
Sustained-propulsion design suited for medium-to-long-range engagements.

Derby
Lightweight active radar air-to-air missile suited for medium-to-close-range interception.

Kh-31P
Two-stage propulsion relying on high speed to close in on enemy radar sites.

Kh-35U
Subsonic anti-ship cruise missile deploying folding wings after release.

ASM-2
Subsonic anti-ship missile using base-game ship target-tracking mechanics.

PGM 500
Powered electro-optical ground weapon suited for precision strikes against vehicles and facilities.

PGM 2000
Carries a heavier warhead than the PGM 500, suited for large ground targets.

GBU-54B LJDAM
Uses USAF-style appearance; uses electro-optical lock-on in-game without requiring laser illumination.

GBU-62 LJDAM-ER
Uses electro-optical guidance in-game and glides toward the target after deploying flight surfaces.

GBU-64 JDAM-ER
Heavy folding-wing glide bomb suited for standoff bombing.

Grom-2
Folding-wing unpowered glide bomb using electro-optical guidance.

GB250
Uses base-game PAB-series guidance, suited for conventional precision bombing.

GB500
Retains PAB-series electro-optical lock-on, suited for harder targets.

AGM-12C Bullpup
Uses electro-optical lock-on in-game, delivering a heavy warhead under rocket power.

AGM-62A Walleye II
Unpowered electro-optical glide weapon carrying a heavy unitary warhead.

AGM-130A-12
Extends strike range with a booster motor and carries a heavy unitary warhead.

AGM-154 JSOW
Uses folding wings, electro-optical lock-on, and a unitary warhead for long-range glide attacks.

AGM-88C HARM
Used to attack continuously active air-defense radars and radar vehicles.

AGM-122 Sidearm
Lightweight short-range anti-radiation missile suited for nearby radar threats.

---

## Compatibility

- Coexists normally with Aryx series (F16M/F99/FS‑41/FS‑3, etc.) and other mods.
- Add‑on mods (`YJ18DynamoSwap` / `YJ20DynamoSwap`): Players requiring shipboard launch should install them separately.

---

## Known Limitations

- Other known issues are subject to actual in‑game experience; feedback is welcome.

---

## FAQ

**Q: I can't find a certain weapon in the hangar.**  
A: That hardpoint does not support the corresponding vanilla weapon slot (see Mounting Position table above).

**Q: Will uninstalling corrupt my saves?**  
A: No, this pack does not modify save files.

**Q: Does it conflict with other missile mods?**  
A: Each weapon has an independent GUID; they generally coexist normally. If you encounter anomalies, please report to the author.
