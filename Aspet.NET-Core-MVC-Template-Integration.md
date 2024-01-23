# Template Integration Documentation

## Step 1: create new project Web like u see in the img
 
![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/79ff3a78-3713-404f-9b03-de5c8922418e)

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/01db7efc-a4a7-4c4f-b9d8-6f2a8e6cd975)

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/0f1a777a-9f0f-4649-8578-1a613ddef947)

> this is the default project structure 


![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/7d7021cb-bdfe-43d8-923a-4a90adbe4782)


- **wwwroot:** Contains static assets such as CSS, JS, fonts, and images.

- **Controllers:** Lists APIs, each function redirects to a view mapped in the corresponding folder.

- **Views:** Each folder (e.g., Home) corresponds to a controller.

- **Shared:** Contains reference pages that are extended by other views; all should start with '_'.

- **program.cs:** Contains middleware configuration.

> when u run it it looks like that 

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/e7a25b01-1683-4b64-9ee6-5a3220825590)


## 1.1 download temlplate 

  -for me i'm using this website for free Template [Lien](https://w3layouts.com/?s=website&post_type=product)

> i chose this template : [dentition Template ](https://w3layouts.com/template/dentition-a-dental-clinic-website-template/)

# 1.2 Add function selon nbr pg contient in template for me i have (Services page, home page , about page, Contact page )


![Capture d’écran (599)](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/1ff64567-53df-4638-92fd-883c7f0137a6)


> add the link View with function to be render when u call that function 

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/edf4baeb-f351-4ef0-b6f6-7aedb9cb73d0)


> chose after Vue Razor - Vide

**Repeat that to other function that u have**

## Step 2: start adding the template

### 2.1  We start by footer and Header
 
* openning my index.html template that i download 

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/73d2f1e2-f67d-4b5e-9ee1-f628b9c06054)

* copie of the Header block 


![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/068a2eb4-a309-4cf1-8ada-4f62b370c9cf)


* open the _Layout.cshtml in the Shared Folder comment or delete the Header exist and put the one that u already copies

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/7e5a7af9-8ba5-45db-bda5-aa5f79dec230)

* the same for the Footer

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/4d3d4780-4af0-4707-b721-83bc0958313c)

> passe it here 
![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/dd2a4f51-35de-4b01-90e7-6bf3917a469e)

* Now still we add the js/css 

![Capture d’écran (603)](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/a4ae4ac6-2983-4106-91f2-ff8876b5820a)


* know go back to _Layout.cshtml add the js and css u have with the exist one in the file 


○ blue : already exist import at the creation of project 


○ red : what i change in the import  


![Capture d'écran 2024-01-22 180748](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/183565b9-0f94-47d9-a550-b9bddb475805)


> the `@RenderBody()` that the element will change depend by URL looks like <router-oultet> in Angular

![Capture d’écran (604)](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/28e7c6aa-6287-42d9-ae18-810c00df355b)

* go to index and just put the rest of the body code without the # _footer_ and # _Header_ 

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/6a35566a-2234-4376-9deb-63d4e3ae98be)

* put it inside the Home>index.cshtml in the project and make small chage in the src='' import like what i show in the last step 

![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/7bc4af45-338f-42e2-812d-d03b600b0b22)

* do this Home>Contats.cshtml////Home>About.cshtml///Home>Contats.cshtml .... with page u have 

![Capture d'écran 2024-01-22 182453](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/63e9d22d-0980-4174-961f-90f3c2c8bb6c)

## Step 3: now juste rest to add the link betwen page  

### 2.1 go back to the   <!-- header --> in _Layout.cshtml


○ i change this link code 

```Html 
<li class="nav-item">
<a class="nav-link active" aria-current="page" href="index.html">Home</a>
</li>
```


○By the one in the img


![image](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/58671493-4f29-4f05-b966-1ace07d047cb)

`<a href="@Url.Action("About", "Home")"> About </a>`
> @Url.Action([name_function], [Controller_name])

# Result 

![Project 23](https://github.com/Amir0055/IntegrationTemplate_ASP.NET-Core--MVC/assets/93008466/1d949a83-9980-4eff-a875-b4a6df1855e2)

