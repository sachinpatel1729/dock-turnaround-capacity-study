# Dock Turnaround Capacity Study

An AnyLogic discrete-event model of a distribution center's docks. It asks one question: how much truck volume can the docks handle before the 2-hour turnaround target breaks?

Video walkthrough: [VIDEO LINK]

## What the model covers
- Inbound and outbound trucks, from gate in to gate out, including the yard wait
- 5 inbound dock doors, with door setup and paperwork time
- 30 forklifts for unloading, putaway, picking and loading
- Full-pallet storage racks

Not covered: case picking, labour shifts and breaks, equipment downtime.

## Options tested
| Option | How it is modelled |
|---|---|
| Faster door setup | Door setup cut from triangular(5, 10, 15) to (2.5, 5, 7.5) min |
| Appointment slots | Trucks arrive within ±20% of a booked slot instead of at random |
| Sixth inbound door | One more door, opened only in this scenario |

## Experiments
Each experiment has 10 runs per set-up, with the same random seeds in every set-up:
- Capacity: the most trucks per hour the doors can clear
- Normal day: 4 to 7 inbound trucks per hour
- Peak day: a 2-hour rush at double volume

## Results
- The doors are the constraint, at 97% busy. The forklifts are only 31 to 37% busy.
- Faster door setup adds 17% capacity, close to the 20% from building a new door.
- Appointment slots add no capacity, but in the rush they keep the yard queue near 1 truck instead of 3.7.
- Recommendation: digital appointment slot booking for the yard, plus digital paperwork. Add a door only if volume grows past about 9 trucks per hour.

## How to run it
1. Install AnyLogic. The free Personal Learning Edition is enough.
2. Open `Warehouse_Forklift_Conveyor.alp`. The experiment results are saved as CSV files in the same folder.
3. In the Projects panel, pick an experiment and click Run.

## Notes
- Built on AnyLogic's Distribution Center example model.
- The process times are illustrative and do not come from a real site.
- The Personal Learning Edition caps runs at 5 hours. That is why capacity is measured with the doors saturated rather than over a full day.

Sachin Patel
