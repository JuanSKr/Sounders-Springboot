# 🍃 Sounders - Social Network made in SpringBoot

![Sounders-SocialNetwork](https://i.imgur.com/Uq7AT4d.png)

This project is a social media web application implemented using Java and JavaScript with the Spring Boot framework and Maven for dependency management. It provides a platform for users to interact by posting content, liking, and commenting on posts.

## Features

- Home Page: The application has a main home page where users can view all posts.  
- Likes: Users have the ability to like posts. The number of likes a post has received is displayed.  
- Comments: Users can comment on posts, fostering interaction and discussion.  
- Posting: Users can create posts with or without photos. This allows for a variety of content to be shared.  
- Profiles: Each user has a profile page where they can view their own posts. Users can also view other users' profiles.  
- Profile Editing: Users have the ability to completely modify their profiles, allowing for personalization and updates as needed.

## Screenshots

### Home Page
![Sounders-Home](https://i.imgur.com/Sh5Po6F.png)
*Description: The main home page where users can view all posts.*

### Profile Page
![Sounders-Profile](https://i.imgur.com/X9vzexc.png)
*Description: User's profile page showing their posts and information.*

## Technologies Used
- Java
- Thymeleaf
- HTML & CSS
- BootStrap 5
- JavaScript
- Spring Boot
- Spring Security
- Hibernate
- MySQL
- Maven

## Installation Instructions

Use JDK 17 or 21, Maven 3.9, and a running MySQL server.

1. Clone the repository and enter the directory that contains `pom.xml`.

   ```sh
   git clone https://github.com/JuanSKr/Sounders-Springboot.git
   cd Sounders-Springboot
   ```

2. On your local MySQL server (`localhost:3306`), create the database if your application user cannot create it automatically.

   ```sql
   CREATE DATABASE IF NOT EXISTS sounders CHARACTER SET utf8mb4;
   ```

   Hibernate creates the tables on startup. Use a MySQL account that can create and update tables in `sounders`.

3. Set the database credentials in the terminal you'll use to build and run the app. Replace `your_mysql_user` with your MySQL username.

   **Bash**

   ```bash
   export SPRING_DATASOURCE_USERNAME='your_mysql_user'
   read -rs -p 'MySQL password: ' SPRING_DATASOURCE_PASSWORD
   export SPRING_DATASOURCE_PASSWORD
   ```

   **PowerShell 7.1+**

   ```powershell
   $env:SPRING_DATASOURCE_USERNAME = 'your_mysql_user'
   $env:SPRING_DATASOURCE_PASSWORD = Read-Host 'MySQL password' -MaskInput
   ```

   If MySQL runs elsewhere, set `SPRING_DATASOURCE_URL` to override the [default JDBC URL](src/main/resources/application.properties). For example, use `jdbc:mysql://localhost:3307/sounders` for port 3307.

4. Build and run Sounders in the same terminal. Keep MySQL running during the build because the test loads the application and connects to the database.

   ```sh
   mvn clean package
   java -jar target/sounders-0.0.1-SNAPSHOT.jar
   ```

## Getting Started

1. Access the Sounders web application at `http://localhost:9000`.
2. Sign up for an account or log in if you already have one.
3. Explore, share, and connect with others who share your musical interests.

## Acknowledgments

A special thanks to [PeriR3](https://github.com/PeriR3) for the outstanding web design contributions to Sounders. The visually appealing and user-friendly design elements greatly enhance the overall user experience of the social network platform.

## License Information

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.


