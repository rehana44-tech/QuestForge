
# QuestForge ⚔️

QuestForge is a console-based RPG (Role-Playing Game) developed using Java. Players take on the role of an adventurer, battle enemies, manage their inventory, use health potions, and complete quests.

The project was built to practice and demonstrate core Java programming concepts, particularly Object-Oriented Programming (OOP), through a small interactive game.

## Features

- **Player System:** Create and manage a player with health and weapons.
- **Combat System:** Engage in turn-based battles with enemies.
- **Inventory Management:** Add, remove, and manage items.
- **Health System:** Take damage, defend against attacks, and restore health using potions.
- **Quest System:** Track quest progress and completion or failure.
- **Save and Load:** Save game information and continue a previous game.
- **Interactive Menu:** Navigate through the game using menu options.

## Technologies Used

- **Programming Language:** Java
- **IDE:** Visual Studio Code
- **Version Control:** Git and GitHub
- **Data Storage:** Text files using Java File I/O

## Java Concepts Demonstrated

| Concept | How it is used in QuestForge |
|---|---|
| Classes and Objects | Represent players, weapons, enemies, inventory, and quests. |
| Encapsulation | Protect object data using private fields and public methods. |
| Inheritance | Goblin and Dragon inherit from the abstract Enemy class. |
| Polymorphism | Different enemy types provide their own attack implementations. |
| Abstraction | Abstract Enemy class defines common enemy behavior. |
| Interfaces | FireBreather defines behavior for fire-breathing characters. |
| Collections | ArrayList is used to manage inventory items. |
| Enums | QuestStatus represents the different states of a quest. |
| Exception Handling | IOException is handled during file operations. |
| File Handling | FileReader, BufferedReader, and FileWriter are used for saving and loading game data. |

## Project Structure

```text
QuestForge/
│
├── src/
│   ├── Game.java
│   ├── Player.java
│   ├── Enemy.java
│   ├── Goblin.java
│   ├── Dragon.java
│   ├── Weapon.java
│   ├── Inventory.java
│   ├── Quest.java
│   ├── QuestStatus.java
│   └── FireBreather.java
│
├── out/                 # Compiled Java class files
├── savegame.txt         # Saved player information
└── README.md            # Project documentation
```

### Main Components

- **Game.java:** Contains the main menu, game flow, combat system, and save/load functionality.
- **Player.java:** Manages player information, health, attacks, and healing.
- **Enemy.java:** Abstract parent class for different enemy types.
- **Goblin.java and Dragon.java:** Define specific enemy behaviors.
- **Weapon.java:** Represents weapons and their damage values.
- **Inventory.java:** Manages the player's items.
- **Quest.java:** Handles quest objectives and progression.
- **QuestStatus.java:** Defines the possible quest states.
- **FireBreather.java:** Interface for fire-breathing behavior.

## Getting Started

Follow these steps to run QuestForge on your local machine.

### Prerequisites

Before running the project, make sure you have:

- Java Development Kit (JDK) installed.
- Visual Studio Code or another Java-supported IDE.
- Git (optional, for cloning the repository).

### 1. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/rehana44-tech/QuestForge.git
```

### 2. Navigate to the Project Folder

```bash
cd QuestForge
```

### 3. Compile the Java Files

```bash
javac -d out src/*.java
```

### 4. Run the Game

```bash
java -cp out Game
```

The game menu will appear in your terminal. Follow the on-screen instructions to start playing.

## Learning Outcomes

Through the development of QuestForge, I gained practical experience in:

- Applying Object-Oriented Programming principles in a real project.
- Designing classes and relationships between objects.
- Implementing inheritance, abstraction, interfaces, and polymorphism.
- Managing collections using ArrayList.
- Handling file operations for saving and loading game data.
- Building interactive console applications using Java.
- Using Git and GitHub for version control.
