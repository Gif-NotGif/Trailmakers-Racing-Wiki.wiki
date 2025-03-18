Your vehicle needs engines to move. Some engine types are more efficient than others, and can be divided into two categories: vanilla engines and glitched engines.

# Vanilla Engines

These engines are provided right out of the box, and can easily be included in any build. These are typically the only engines to be considered "glitchless".

## Ground Propulsion Systems
These engines provide power directly to the wheels, and only work when in contact with the ground. These engine types usually have huge acceleration when compared to thrust-based engines, but have a comparatively low top speed.

![image](https://github.com/user-attachments/assets/55f09341-f9b3-406d-8a65-47baa4a2b5c0)

| Bulldawg engine | Raw engine | Dragon engine |
|--|--|--|
| 1 core | 2 cores | 3 cores |
| 9.4kg | 59.6kg | 25kg |
| High acceleration, low top speed | Low acceleration, high top speed | High acceleration, high top speed |

> [!TIP]
> These engines are slower compared to aerodynamic propulsion systems. However, it can be a good strategy to use a single dragon engine alongside aerodynamic systems to help provide high acceleration.

## Aerodynamic Propulsion Systems
These engines provide thrust, rather than power wheels. They work regardless of whether your vehicle is in contact with the ground. They do not have an inherent top speed, and are instead limited by drag and other external forces. These engines can propel vehicles to supersonic speeds. 

![image](https://github.com/user-attachments/assets/9f275e01-1caf-49ca-ad6b-b090bdb9bb1f)

When using this type of engine, proper placement is crucial. Ensure horizontal symmetry and carefully consider the front and rear positioning. Front-mounted engines "pull," while rear-mounted engines "push." For optimal performance and stability, aim to align the center of thrust as close as possible to the center of mass.

Choosing the correct engine depends on several factors, but the most important to consider are:
* How much thrust will I get per power core?
* How heavy is the engine?

It is important to maximize your thrust-to-power-core ratio. Vehicles with higher thrust will both accelerate faster as well as reach a higher top speed before succumbing to the forces of drag. Equally important is your thrust-to-weight ratio. Heavier engines will add to your vehicle's overall weight, making it more difficult to accelerate and hold speed through turns.

> [!TIP]
> Some engines take a long time to spin up to full speed. You can get around this by "priming" the engines. To achieve this, you can activate them with a small input of ~0.05 using a logic block such as a NOR gate.

It may be helpful to refer to the information below to make your engine selection:

### Thruster Chart
Engine | Power Cores | Weight (kg) | In-game Power | Avg Thrust (kg) | Thrust to Power Core | Thrust to Power | Thrust to Weight
-- | -- | -- | -- | -- | -- | -- | --
Large Jet | 4 | 40 | 800 | 285.55 | 71.39 | 0.357 | 7.14
RAW Jet (Pulsed) | 2 | 53.1 | 750 | 88.15 | 44.08 | 0.118 | 1.66
Large Propeller | 3 | 25 | 300 | 125 | 41.67 | 0.417 | 5.00
Propeller | 2 | 12.5 | 200 | 71.4 | 35.70 | 0.357 | 5.71
Dragon Jet | 3 | 30 | 300 | 107.05 | 35.68 | 0.357 | 3.57
Rocket   Engine | 20 | 100 | 1800 | 641.7 | 32.09 | 0.357 | 6.42
Space Thruster | 3 | 15 | 250 | 89.3 | 29.77 | 0.357 | 5.95
Thruster | 1 | 9.8 | 80 | 28.55 | 28.55 | 0.357 | 2.91
Rocket Thruster | 1 | 9.8 | 60 | 21.425 | 21.43 | 0.357 | 2.19

| ![image](https://github.com/user-attachments/assets/3101ac41-93f7-4e05-94ca-e765c0bb72a9)|![image](https://github.com/user-attachments/assets/86111d43-ce73-4c6d-a1c1-a49ead755a15) |
|--|--|

# Glitched Engines

Unlike the vanilla engines, these engines are not provided by the building system. Instead, you will need to construct them yourself. Often, these engines use un-intended game mechanics to produce thrust, thus earning them the title "glitched" engines.

> [!NOTE]
> This section is a work in progress

### UFO Engine


### Bionic Engine


### Gravity Drive


### Quantum Drive


### Splitter Engine (Hinge Glitch)


### Artifact Drive


### Negative Drag (Expo)