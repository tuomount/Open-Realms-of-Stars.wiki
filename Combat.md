#Combat

FIXME: This text is written as a plan not how it actual implementation will be
done.

## Space combat

There are two different defense methods: Shields and armor.
There are three different attack methods: Beam weapons, mass drives/Railguns,
Torpedos/Missiles.

Shields protect against beams, armor against mass drives/rail guns.
Torpedos can be ECM(Destoys shields), photon(Shield protect), HighExplosive(Armor)


|Attack Type    | Shield | Armor | Hull | Need energy | Accuracy |
|---------------|--------|-------|------|-------------|----------|
| Beam Weapon   | 100%   |  50%  | 100% |  Yes        | 100%     |
| Mass drive    |  50%   | 100%  | 100% |  Yes, a lot | 50%      |
| ECM torpedo   | 100%   |  0%   |  0%  |  No         | 50%      |
| Photon torpedo| 100%   |  50%  | 100% |  Yes        | 75%      |
| HE missile    |  50%   | 100%  | 100% |  No         | 50%      |

Ships also need to have energy source. This allows them to use
components. Ships also have propulsion system which allows them to move in
combat. If damage is equal to shield or armor then one shield or armor
is destroyed. Shields can be regenerated during the combat while armor is not.
Armor is restored between combat. If there is surplus damage then rest of
damage goes to hull. Each component has hull points and if those drop to
zero or below component is destroyed and cannot be used until repaired.

Amount of hull points per component depends on ship model. Smaller ships have
less hull points than big ones. Smaller ships also can fit fewer components.

## Planetary invasion

Occupied planets can be invade either by bombing it from orbit. Which destroys
planetary improvements or even increases radiation if nukes are used. Other
option is make ground invasion where troops fight against population. There
planetary improvements are not destroyed but new population after occupy might
be smaller.

