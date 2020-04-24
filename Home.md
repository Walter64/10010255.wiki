App consists of five Pages and two Services

Pages
Home Page
News Page
Photo Service Page
Forms Page
Display Form Page

# Services
HttpClient with supporting services for XSRF. Automatically imported by HttpClientModule.
This service is used to retrieve data from across the web as it allows the app to perform HTTP requests.
The news-page utilises this service

# Plug-in
Ionic Native Cordova plugin camera, to allow the app to take and photos, and to access existing photos on device. The photo-service page utilises this plugin.

# Home Page
The home-page, bears the title "News Today".
Its UI consists of an Image and four buttons all stacked vertically.
The image is embedded in the app in the images folder.
The image is displayed using an ion-card component.

![home-page](https://github.com/Walter64/10010255/blob/master/src/assets/images/AppHomePage.JPG)

# News Page
Click on News Page button on Home Page
The home-page, bears the title "Latest News".
The news-page, utilises the HttpClient to retrieve data from a news API on the web.
The data display is the news headlines, displayed within an ion-card.
The card consists of an ion-image, ion-header, ion-content.
On image has a button attribute and on clicking the image, app navigates to an external website, the source of the story.

![news-page](https://github.com/Walter64/10010255/blob/master/src/assets/images/AppNewsPage_1.JPG)

# Photo Services
Click on Photo Service Page button on Home Page
The photo-service page, bears the title "Photo Services".
The photo-service, utilises the Ionic Native Cordova plugin camera which allows the app to use the device's camera functionality.
The UI of the page consists of an image placeholder, an ion-card header, two buttons.
This page take a photograph and display the image in the image placeholder.
It can also access the device's photo gallery and display the image in the placeholder.
The is one button to take a photo, and one to access the device's gallery.

![photo-services](https://github.com/Walter64/10010255/blob/master/src/assets/images/AppPhotoServicesPage.JPG)

# Forms
Click on Create Forms Page button on Home Page
The form page is essential part one of a two part storage procedure, the other part being the display-form page which retrieves the data and displays it.
The form page creates and stores the entered data to the device's local storage. 
The forms page, bears the title "Create Form Page".
The forms page imports the angular formsModule in order to use ngModule which is needed to add formsModule also to do two way binding.
The UI of the page consists of three ion-item items, for the first name, last name, and id number.
Each item consists of an ion-label and an ion-input.
There is also a button below these fields which invokes a function "onSave()" which sets these values in local storage on the device, form within the forms.page.ts file.

![forms-page-one](https://github.com/Walter64/10010255/blob/master/src/assets/images/AppCreateFormsPage_1.JPG)

![form-page-two](https://github.com/Walter64/10010255/blob/master/src/assets/images/AppCreateFormsPage_2.JPG)

# Display Form
Click on Access Forms Page button on Home Page
The form page is essential part two of a two part storage procedure, the other part being the form page which creates the data and stores it.
The UI consists of three ion-items, for the first name, last name, and id number.
The data is retrieve and displayed in these fields on the loading of the page.
The functionality for the retrieval the data is in the display-form.page file.

![display-form-page](https://github.com/Walter64/10010255/blob/master/src/assets/images/AppDisplayFormsPage.JPG)

# The Storage
Data is created and stored in the device's local storage.
Data can be retrieve and displayed.
Data persists, when app closes and reopens.

# Back Button
Each page with the exception of the home page has a back button which navigates to the home page.





















