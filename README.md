<a id="readme-top"></a>

<div align="center">
  <h1>Light-Years Faraway 👨‍🚀👩‍🚀</h1>
  <p>A space-themed desktop game about three astronauts finding their way back to Earth</p>
<img src="SpaceGame/Resources/MainMenu.png" alt="Main menu" width="400">

</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#how-to-play">How to Play</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

## About The Project

Light-Years Faraway follows three astronauts (Minx, Ire and Xenon) from outer space back to Earth. It has log in and sign up pages, a main menu, storylines with guides, character selection, three mini-games and an ending page.

It was my final project for the OOP10 course (BSIT, Year 2) at Angeles University Foundation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework_4.7.2-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-0078D4?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

| Area | Tools |
|---|---|
| Language | C# |
| Platform | .NET Framework 4.7.2 |
| User interface | Windows Forms |
| Database | MySQL (XAMPP), MySQL Connector/NET |
| IDE | Visual Studio |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

- Windows
- Visual Studio with the .NET desktop development workload and .NET Framework 4.7.2
- MySQL, for example through [XAMPP](https://www.apachefriends.org)
- [MySQL Connector/NET](https://dev.mysql.com/downloads/connector/net/)

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/EJD222/light-years-faraway.git
   ```
2. Start MySQL in XAMPP and create the database and table
   ```sql
   CREATE DATABASE gameusers;
   USE gameusers;
   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     username VARCHAR(50) NOT NULL,
     password VARCHAR(50) NOT NULL
   );
   ```
3. Open `Light-YearsFaraway.sln` in Visual Studio
   - The project points to MySQL Connector/NET 8.0.31. If `MySql.Data` shows as missing, remove that reference and add your installed version
4. If your MySQL login is not `root` with an empty password on port `3306`, change the connection string in `SpaceGame/DB.cs`
5. Press **F5** to build and run

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## How to Play

Sign up, log in, then start from the main menu. Each game has its own part of the story.

| Game | Goal | Controls |
|---|---|---|
| Lost In Space | Find all the items before time runs out | Mouse click |
| Falling Stars | Catch the falling stars | Left and right arrow keys |
| Back To Earth | Guide the spaceship through the maze to Earth | Mouse |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```
light-years-faraway/
├── Light-YearsFaraway.sln
└── SpaceGame/
    ├── *.cs            screens and game logic
    ├── DB.cs           MySQL connection
    ├── Properties/     assembly info and resources
    └── Resources/      game assets
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

EL-J Diaz: [@EJD222](https://github.com/EJD222)

Project link: [https://github.com/EJD222/light-years-faraway](https://github.com/EJD222/light-years-faraway)

## Copyright and Disclaimer

Copyright © Elmalia Jane S. Diaz. All rights reserved. Please do not copy, reuse or redistribute this code without permission. This notice covers the original source code only, not third-party characters, names, artwork or other assets.

This is a student project. Artwork, fonts and other third-party assets belong to their respective creators.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
