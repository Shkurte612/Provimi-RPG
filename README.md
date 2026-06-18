# Action RPG Game - Dokumentimi i Projektit

Ky projekt është një lojë **Action RPG** e zhvilluar në Unity me pamje **Top Down Perspective**.

Lojtari kontrollon karakterin duke klikuar me mouse në terren dhe karakteri lëviz drejt pozicionit të zgjedhur duke përdorur sistem navigimi. Gjatë lojës lojtari mund të përdorë abilities të ndryshme për të luftuar enemies.

# Sistemet e Implementuara

## Player Movement System

Lojtari kontrollohet në pamje Top Down.

Funksionalitetet:
- Lëvizja e karakterit bëhet përmes klikimit me mouse në terren.
- Përdoret NavMesh Agent për navigim.
- Karakteri lëviz automatikisht drejt pikës së klikuar.

---

# Ability System

Loja përmban një sistem abilities që i lejon lojtarit të përdorë aftësi të ndryshme gjatë luftimit.

Janë implementuar minimum 3 abilities:

- Ability 1
- Ability 2
- Ability 3

Abilities përdoren përmes tastave:

- Q
- W
- E

---

# Ability Data Driven System (ScriptableObject)

Të dhënat dhe funksionalitetet e abilities menaxhohen përmes ScriptableObject.

Çdo ability merr parametrat e saj nga ScriptableObject:

- Damage
- Cooldown
- Range
- Efekte të ability

Ky sistem lejon krijimin dhe ndryshimin e abilities pa modifikuar kodin kryesor.

---

# Game Manager System

Loja menaxhohet nga një Game Manager i implementuar me **Singleton Pattern**.

Game Manager kontrollon:
- Gjendjen e lojës.
- Sistemet kryesore të gameplay.
- Menaxhimin e komponentëve të lojës.

Singleton siguron që vetëm një Game Manager të ekzistojë gjatë ekzekutimit të lojës.

---

# Enemy System

Enemies ndjekin një rrugë të paracaktuar drejt lojtarit.

Funksionalitetet:
- Lëvizja e enemies drejt objektivit.
- Ndjekja e rrugës së caktuar.
- Marrja e damage nga abilities.
- Menaxhimi i health.

---

# Enemy Factory System

Enemies krijohen përmes Enemy Manager duke përdorur **Factory Pattern**.

Enemy Manager është përgjegjës për:
- Krijimin e enemies.
- Spawn-in e llojeve të ndryshme të enemies.
- Menaxhimin e krijimit të tyre gjatë lojës.

Factory Pattern lejon krijimin e enemies në mënyrë të organizuar pa varësi direkte nga kodi kryesor.

---

# Enemy Data System (ScriptableObject)

Çdo enemy merr parametrat e tij përmes ScriptableObject.

Parametrat përfshijnë:

- Health
- Speed
- Damage
- Karakteristika të tjera

Janë implementuar 3 lloje të enemies me statistika të ndryshme.

---

# Funksionalitetet e Lojës

- Top Down Action RPG gameplay.
- Lëvizja e lojtarit me klikim mouse.
- Ability system me 3 abilities.
- Përdorimi i abilities me Q, W, E.
- Ability data management me ScriptableObject.
- Enemy movement dhe ndjekje e lojtarit.
- Enemy spawning me Factory Pattern.
- Enemy data management me ScriptableObject.
- Game Manager me Singleton.

---

# Project Management

Projekti është menaxhuar duke përdorur GitHub për ruajtjen dhe versionimin e kodit.

Detyrat kryesore:

| Task | Status |
|---|---|
| Krijimi i skenës së lojës | Completed |
| Implementimi i Player Movement | Completed |
| Krijimi i Ability System | Completed |
| Krijimi i Ability ScriptableObjects | Completed |
| Implementimi i Game Manager Singleton | Completed |
| Krijimi i Enemy System | Completed |
| Implementimi i Enemy Factory Pattern | Completed |
| Krijimi i Enemy ScriptableObjects | Completed |
| Testimi i lojës | Completed |
| Build për Windows | Completed |

---

# Teknologjitë e Përdorura

- Unity Engine
- C#
- NavMesh Agent
- ScriptableObjects
- Singleton Pattern
- Factory Pattern
- GitHub
