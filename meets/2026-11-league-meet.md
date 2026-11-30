---
title: League meet notes, week of Nov 22, 2026
description: Game notes, learnings, strategy, and action items from our league meet
---

# League meet notes

FTC Team 35888 · League meet, week of Nov 22, 2026

[Game notes](#game-notes) · [Learnings](#learnings-from-the-5-rounds) · [Strategy](#strategy) · [Other teams](#other-teams) · [Action items](#action-items) · [Robot tags](#robot-tags) · [Ideas](#ideas-and-interesting-projects) · [References](#references)

## Top priorities before the next meet

1. Sync the game controller and Control Hub software (a disconnect disabled our robot for a game).
2. Stop the robot from taking in more than 4 pollen or nectar (risk of a 20-point MAJOR FOUL).
3. Add a way to eject the other team's nectar (risk of a yellow card).
4. Secure the ground pin to the robot frame (checked at the next meet for the robot to qualify).

## Game notes

5 games in all.

| Game | Notes |
| --- | --- |
| 1 | Went well, without any issues.<br>**AUTO:** our robot moved straight forward into the zone and was very close to being pushed out, because the other team occupied most of the zone.<br>**TELEOP:** the robot spent most of its time securing the balls in the garden and releasing the pollen from the flower on the near side, then returned to the zone.<br>*Note to ourselves: leave at least half the zone for the other team, and coordinate both the starting and ending positions of AUTO.* |
| 2 | **AUTO:** starting in position 2, the robot turned left, moved forward toward the zone, turned around, and backed into the wall. Touching the wall meant the robot technically did not LEAVE. Going forward, we have to end some distance away from the wall.<br>*The manual confirms this: LEAVE requires the robot to not be contacting the perimeter wall at the end of AUTO (Section 10.5.4, p. 90).*<br>**TELEOP:** the game controller malfunctioned. The Driver Hub kept disconnecting and reconnecting from the gamepad, and the robot did not move from its location for the rest of the game. |
| 3 | **AUTO:** from position 1, the robot was able to LEAVE and enter the loading zone.<br>**TELEOP:** the robot attempted to release balls from the flower, but the battery came loose. When we kept going, the connector disconnected and the robot turned itself off. Its tail end was still in the loading zone, so we technically returned to the loading zone for the 5 points.<br>*PARK only requires the robot to be at least partially in the LOADING ZONE (Section 10.5.4, p. 90).* |
| 4 | We discovered the strategy of occupying the space the other team shoots from by spinning there.<br>We also discovered our robot can scoop up more than 4 balls at a time. We were given a verbal warning to shake them out before a yellow card.<br>*Matches G407: verbal warning first, then MAJOR FOUL + yellow card if strategic (p. 108).* |
| 5 | No controller or power issues.<br>We were very aware of the battery browning out: AUTO turns were slower than before, so the robot would not turn as far. We charged the battery in the 10 minutes we had between games.<br>We made our one and only attempt to shoot a ball (at 2:04 in the video), since we didn't have a feeder at that time. |

## Learnings from the 5 rounds

Issues worth investigating so we can prevent them. Some were addressed at the meet.

| Issue | What happened | Status |
| --- | --- | --- |
| Expansion size | Fully extended, the robot was just barely under 24 in. We need to adjust the current scooper and keep future scooper designs within the limit with some margin. *R105: 18 × 24 × 29 in. fully expanded, physically constrained without software (p. 122).* | Open |
| Battery slipping out | In Game 3 the battery came loose, the connector disconnected, and the robot turned off. We changed the battery placement and added a vertical strip so it doesn't slip out. That helped. *Learning: secure the battery so it can't slip out, for example with a vertical strip, and check it before each match.* | Fixed |
| Turn accuracy | As the battery ran down, the 90 degree turn in the starting AUTO routine fell short. Our programmer added extra degrees to reach 90. In Game 5, AUTO turns were slower and shorter from browning out. We charged in the 10 minutes between games. | Open |
| Scooper bending | The scooper tends to bend when releasing pollen from underneath the flower. | Open |
| Servo condition | The servo may be somewhat damaged and needs to be re-examined. Consider alternatives to direct drives. | Open |
| Pollen flying out | Scooped pollen tends to fly out, so we need a cage. | Open |
| Scooping too many | The scooper tends to take in too many. In Game 4 we got a verbal warning to shake them out before a yellow card. More than 4 pollen or nectar is a foul, and we cannot take in the other team's nectar. *G407: max 4 scoring elements (MAJOR FOUL + yellow card if strategic). G408: no opponent nectar (yellow card if strategic). p. 108.* | Open |
| Controller disconnecting | The game controller kept disconnecting and reconnecting, likely because its software and the Control Hub's are out of sync. This disabled our robot for the rest of Game 2. | Open |
| Touching the wall in AUTO | In Game 2 we backed into the wall on purpose, which cost us the 3 LEAVE points. Moving forward, the robot can touch the wall and then move about an inch away from it during AUTO. *LEAVE (3 points) requires not contacting the perimeter wall, assessed at the end of AUTO (Section 10.5.4, p. 90).* | Learning |
| Coordinating with our alliance partner | Talking with the partner team beforehand, after the schedule was released, to decide starting positions was helpful. Having a choice of starting positions helped in case our partner needed the same space. Occupy only half of the zone, or explain this to our partner during preparation before the games. Coordinate both the starting and ending positions of AUTO (see Game 1). | Learning |
| Scouting on game day | On game day, teams scout other teams to gather information for collaboration. Scouts asked how reliable our launcher and flower feeding are, looking for partners to team up with later in the season. | Learning |
| Sharing the human loader | One human loader is allowed for the 2 allied teams. During the games, other teams asked to have their person be the human loader. If we want to use a human loader, we need to coordinate with our ally. *The manual lists HUMAN PLAYER as a DRIVE TEAM role (Table 10-1, p. 82).* | Learning |

## Strategy

- **Occupy the opponent's launch spot.** Spin in place where they need to be to launch. Discovered in Game 4. *No pinning by contact over 3 s (G421, p. 114).*
- **Spin to eject from the top.** A quick spin throws a ball out of our open top. *Relates to action items 3 and 9.*
- **Occupy the opponent's garden area.** Keep them from scoring in it, and eject pieces out of it. *Clearing a garden is allowed (p. 89). Blocking access to scoring elements (nectar, pollen) risks a MAJOR FOUL + yellow card (G411, pp. 109–110).*

## Other teams

- Teams range from community teams of 7th graders up to high school classes. Some high school class teams use FTC as an early-season robotics competition and FRC as a later-season one.
- The teams were very welcoming to rookie teams.
- One team gave us a bag of gifts, candies, and a first aid kit for the robotics team.
- Scouts from other teams asked about our robot, looking to team up later in the season. They asked how reliable the launcher is and how reliable feeding the flower is.

## Action items

Ordered by how likely each one is to earn or lose us points. A disabled robot loses a whole match; a MINOR FOUL gives the opponent 5 points and a MAJOR FOUL gives them 20 (Section 10, p. 92).

| # | Action | Why | Priority |
| --- | --- | --- | --- |
| 1 | Check the game controller and Control Hub software versions and update them so they are in sync. Watch for controller disconnects next time. | This already disabled our robot for a whole game. | High |
| 2 | Add a way to prevent more than 4 pollen or nectar from getting into the robot. | The scooper already tends to take in too many. More than 4 can be a MAJOR FOUL and a yellow card (G407, p. 108). | High |
| 3 | Add a way to eject nectar if we accidentally take in the other team's nectar. | Controlling opponent nectar risks a yellow card (G408). Quickly reversing a piece out is treated as likely not strategic (G407). | High |
| 4 | Secure the ground pin (grounding strap) to the robot frame. | We will be asked to verify this at the next meet for the robot to qualify. R605 allows grounding to the frame only with an approved resistive strap (AndyMark am-4648a, REV-31-1269, or Swyft SR-Ground-01) connected from an XT30 connector directly to the frame (Section 12.6, pp. 135–136). | High |
| 5 | Add margin to the 24 in. expansion limit: adjust the current scooper design, and design future scoopers to stay well under it. | Fully extended, we were just barely under 24 in. R105 limits a fully expanded robot to 18 × 24 × 29 in., enforced physically, not by software (p. 122). Exceeding it is a MAJOR FOUL per instance if strategic (G416, p. 111). | High |
| 6 | Keep more than one starting position ready, in case our partner needs the same space. | Lets us still run AUTO when a partner takes our usual spot. | Medium |
| 7 | Make the 90 degree turn in the starting AUTO routine accurate at any battery charge, for example by using the IMU to measure the turn (see Ideas). | A missed turn in AUTO can cost the moves that follow it. | Medium |
| 8 | Explore localization using AprilTags: estimate the robot's pose (position and heading) from the tags and use it to correct odometry drift. | More accurate AUTO positioning; could also fix the drifting turn in item 7. | Medium |
| 9 | Add a cage so scooped pollen doesn't fly out. | Every pollen that flies out is one we can't score. | Medium |
| 10 | Fix the scooper: stop it bending when releasing pollen from underneath the flower, re-examine its servo for damage, and consider alternatives to direct drives. | A bent scooper or failing servo could stop flower collection mid-match. | Medium |
| 11 | Make 2 blue and 2 red robot tags (see Robot tags). Look into 3D printing them. | Paper signs could be questioned at inspection (R401, p. 128). | Low |

## Robot tags

- **Colors:** 2 blue, 2 red
- **Minimum size:** 6.5 in × 2.5 in
- **Lettering:** white team number 35888 on the alliance color
- **Material:** 3D print later

R401 requires at least 2 signs of a robust material (Section 12.4, p. 128). G414 requires the team number and alliance color to stay identifiable (p. 110).

## Ideas and interesting projects

- **Use the IMU to measure turns.** In AUTO, how far the robot turns and drives depends largely on the battery's remaining charge. Use the IMU (inertial measurement unit) to measure how many degrees the robot has actually turned, so the turn stops at 90 degrees whatever the battery level. *Addresses action item 7.*
- **Secure the scooper on both ends.** Support the scooper at both ends so the robot body takes the load and keeps it from bending. *Addresses action item 10.*

## References

BIOBUZZ presented by RTX, 2026-2027 FIRST Tech Challenge Competition Manual, V1. Latest official manual: [ftc.game/manual](https://ftc.game/manual).

- p. 74, Section 9: SCORING ELEMENTS are POLLEN and NECTAR
- p. 82, Table 10-1: DRIVE TEAM roles, including HUMAN PLAYER
- p. 89, Section 10.5.3 GARDEN Scoring Criteria: gardens are not protected zones
- p. 90, Section 10.5.4 ROBOT Scoring Criteria: LEAVE and PARK
- p. 92, Section 10: MINOR FOUL (5 points), MAJOR FOUL (20 points)
- p. 108, Section 11.4: G407 "No more than 4 at a time," G408 "Don't CONTROL opponent NECTAR"
- pp. 109–110: G411 "Do not hoard SCORING ELEMENTS"
- p. 110: G414 "ROBOTS must be identifiable"
- p. 111: G416 "ROBOTS have construction limits"
- p. 114: G421 "There is a 3-count on PINS"
- p. 122, Section 12.1: R105 expansion limits (18 × 24 × 29 in.)
- p. 128, Section 12.4: R401 "Minimum of two ROBOT SIGNS per ROBOT"
- pp. 135–136, Section 12.6: R605 "The ROBOT frame cannot be used as a current path" (approved grounding straps, Table 12-6)
- p. 169, Section 16 Glossary: CONTROL

[Back to home](/)
