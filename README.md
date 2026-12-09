# GAME_PROGRAM-EX--4
# Attach Rifle with character mesh and implementation bullet spawn from Rifle
````
NAME: Salini A
REG NO: 212223220091
````
## AIM
To create an aiming system (attach and aim a rifle with a character) in Unreal Engine,you’re using a third-person character and a rifle skeletal mesh.


## Procedure

### 1.Attach the Rifle to the Character

Import the Rifle Skeletal Mesh into Unreal Engine.
Open your Character Blueprint (e.g., BP_ThirdPersonCharacter).
In the Components tab:
Add a Skeletal Mesh or Static Mesh component (name it Rifle).
Set its Skeletal Mesh to your rifle asset.

### 2.Attach the Rifle to a socket on the character’s skeleton:

In the Rifle component, set the Parent Socket to something like hand_r (right hand socket).

manually attach in Event Graph:
```
Rifle->AttachToComponent(Mesh, FAttachmentTransformRules::SnapToTargetNotIncludingScale, "hand_rSocket");
```

### 3. Add Aiming Mechanism

Create a Boolean variable called IsAiming.
Set up Input in Project Settings:
Go to Edit > Project Settings > Input.
Add an Action Mapping named Aim (e.g., Right Mouse Button).

### 4. Adjust Camera When Aiming

Add a Camera Boom and Follow Camera.

In Event Graph:
```
When IsAiming = true, zoom the camera in (FOV) and slightly shift it over the shoulder.
```

## Output
<img width="928" height="742" alt="image" src="https://github.com/user-attachments/assets/e0dbbc13-1666-4756-b1b1-7093a5176e71" />



<img width="1236" height="603" alt="Screenshot 2026-12-09 102453" src="https://github.com/user-attachments/assets/da0c1b12-94ca-4508-95b5-0191b48945c9" />


##  Result
Attach Rifle with character mesh and implementation bullet spawn from Rifle is successfully done.
