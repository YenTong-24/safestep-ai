# safestep-ai
Building AI course project
# SafeStep – AI Fall Risk Alert for Elderly People Living at Home

Building AI course project

## Summary

SafeStep is an idea for an AI tool that predicts the risk of a fall for elderly people living alone at home. It uses data from a simple wearable sensor and home care notes, and warns nurses or family members early, before a fall happens.

## Background

Falls are one of the most common reasons why elderly people end up in hospital or lose their independence. Many older people in Finland and in other countries want to live in their own homes as long as possible, but home care nurses can visit them only for a short time each day.

Problems this idea tries to solve:
* Falls are often noticed only after they have happened
* Home care nurses do not have time to follow every client closely
* Early warning signs (slower walking, less movement, poor sleep, new medication) are easy to miss
* Family members living far away cannot see how their parent is doing day to day

My personal motivation: I study Health Technology, and I am interested in how technology can help elderly people live safely and independently at home, and how it can support nurses instead of adding to their workload.

## How is it used?

1. The elderly person wears a small sensor (for example a wristband or a clip on the belt) that measures movement, walking speed, steps per day and sleep.
2. Home care nurses add short notes to the system, for example new medication, dizziness or changes in health.
3. Every day the AI model calculates a fall risk score: low, medium or high.
4. If the risk becomes high, the system sends an alert to the home care nurse and, if the person agrees, to a family member.
5. The nurse can then visit earlier, check medication, or suggest simple changes at home (better lighting, removing rugs, walking aids).

Users:
* **Elderly people living at home** – they get help earlier and can stay independent longer
* **Home care nurses** – they can focus their limited time on clients who need it most
* **Family members** – they get peace of mind

The solution is mostly needed in home care, but it could also be used in nursing homes or after a patient leaves hospital.

## Data sources and AI methods

| Data | Where it comes from |
| ----------- | ----------- |
| Movement, steps, walking speed, sleep | Wearable sensor |
| Medication and health notes | Home care records (with permission) |
| Earlier falls | Patient history |
| Age and basic health information | Patient records |

AI methods (from the Building AI course):
* **Logistic regression** to calculate the probability of a fall in the next days, based on the features above. It is easy to explain to nurses which factors increase the risk.
* **Nearest neighbor method** to compare a new client to earlier clients with similar data and see whether they had falls.
* Later, with more data, **neural networks** could be used to find more complex patterns in the sensor data, for example small changes in walking style.

The model would be trained on anonymised data from home care organisations, where it is known which clients fell and which did not.

## Challenges

* **Privacy:** Health and movement data are very sensitive. The system must follow GDPR, use only data the person has agreed to share, and store data securely.
* **False alarms:** If the system sends too many alerts, nurses may start to ignore them. If it misses real risks, people may trust it too much.
* **Data quality:** Elderly people may forget to wear the sensor or charge it, so the data can be incomplete.
* **Bias:** If the training data comes mostly from one group of people, the model may not work as well for others.
* **It does not prevent falls by itself.** It only gives a warning. A human still has to act, and the final decision always stays with the nurse.

## What next?

* Talk with home care nurses and elderly people to find out what they really need and how alerts should work
* Build a small prototype using open datasets of movement and fall data
* Test the idea together with a home care organisation in a small pilot
* Later, connect the system to existing home care software so that nurses do not need a separate app

Skills and help needed: data science, nurses and physiotherapists with experience of fall prevention, and experts in data protection.

## Acknowledgments

* Inspired by the Building AI course by Reaktor and the University of Helsinki
* Inspired by my Health Technology studies at Turku University of Applied Sciences
