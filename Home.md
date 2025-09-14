## Welcome to the Pterolib wiki!

Here you can learn how to start using the Pterolib library

Below you can select sections in which you can learn how to obtain the information necessary for the library's operation.



# Quickstart
- ## Installation
- - ### Gradle
```gradle
dependencies {
    implementation 'me.marensovich:pterolib:1.0.0'
}
```
- - ### Maven
```maven
<dependency>
    <groupId>me.marensovich</groupId>
    <artifactId>pterolib</artifactId>
    <version>1.0.0</version>
</dependency>
```
> [!NOTE]
> Don't forget to change the library version to the latest available one. <br>[List of versions](https://github.com/marensovich/pterolib/releases) 




- ## Creating your first class with Pterolib
- - ### Using ClientAPI
```java
public class Main {

    public static final String PANEL_ADDRESS = System.getenv("PANEL_ADDRESS");
    public static final String PANEL_CLIENT_API = System.getenv("PANEL_CLIENT_API");

    public static void main(String[] args){
        // Client initialization
        PteroClient pteroClient = new PteroClient(PANEL_ADDRESS, PANEL_CLIENT_API);
        try {
            System.out.println(
                    // Getting server details by its ID
                    pteroClient.getServerManagement().getServerDetails("Your server ID")
            );
        } catch (Exception e) { throw new RuntimeException(e); }
    }
}
```
> [!TIP]
> PANEL_CLIENT_API you should get in your panel. <br> [More](https://github.com/marensovich/pterolib/wiki#how-to-get-a-key-for-clientapi)

- - ### Using ApplicationAPI
- - - > In development, stay tuned for updates

      
> [!TIP]
> You can use ClientAPI and ApplicationAPI modules in the same project.







# FAQ
- ## What is the difference between ClientAPI and ApplicationAPI
The **Client API** allows users to perform actions on servers **they have access to**. This includes server management, file operations, database management, and more.

The **Application API** provides **administrative access** to manage the entire Pterodactyl Panel. These endpoints require administrative privileges and are designed for panel automation, integration with external systems, and comprehensive server management.

- ## How to get a key for ClientAPI
<details> 
<summary> Click to see instructions </summary>

Open your panel site
![img.png](FAQ/ClientAPI/open_your_panel.png)

Click on your account icon
![img_1.png](FAQ/ClientAPI/Click_on_your_account.png)

Select the "API Credentials" tab
![img_2.png](FAQ/ClientAPI/Select_the_API_Credentials.png)

Fill out the required form and click "CREATE"
![img_3.png](FAQ/ClientAPI/fill_form.png)
</details>

> [!NOTE]
> The number of characters in the description must be more than 4

> [!CAUTION]
> When creating a key, write it down immediately. It will be impossible to view the full key again.


- ## How to get a key for ApplicationAPI
- - > In development, stay tuned for updates