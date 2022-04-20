The frontend currently implements the Node JS and React framework.
We have created the following pages:
1.	Home Page
2.	Process Page
3.	Sign Up Page
4.	Sign In Page
5.	Business Idea Page
6.	Investor Dashboard Page
7.	Tags Filter Page
8.	Founder Dashboard Page
9.	Error Page
10.	Settings Page
11.	Privacy Page
 
# Home Page

![home page](https://i.pinimg.com/564x/e8/44/1b/e8441b7b93abb5f5fd38ca6a2d0fc421.jpg)

The home page is the landing page of our website. It includes the following components/information:
1.	Our Mission
2.	How It Works
3.	About Us
4.	Sign Up Button
5.	Sign In Button

* <code>Our Mission</code>: Includes information about the aim of our website and what makes it authentic.
* <code>How It Works</code>: Tell information about how our website works. It also includes a page to tell the user about the process to growing business.
* <code>About Us</code>: Includes information about the frontend and backend developers.
* <code>Sign Up Button</code>: It redirects the user to the sign up page.
* <code>Sign In Button</code>: It redirects the user to the sign in page.

 
# Process Page

![process page](https://i.pinimg.com/564x/1c/c1/d7/1cc1d70f9ba92ad47580819bc3093a8f.jpg)

The process page tells user about the process to grow their business. It includes three basic steps:
1.	Raising Funds
2.	Extend Your Reach
3.	Build Your Business

* <code>Raising Funds</code>: Provides details about ‘Series A, B, C Funding: How It Works’.
* <code>Extend Your Reach</code>: Provides details about ‘How to Increase Customer Retention’.
* <code>Build Your Business</code>: Provides details about ‘What are the key factors to build a business?’.
 
# Sign Up Page

![sign up page](https://i.pinimg.com/564x/86/2e/e1/862ee15f5f0785879add134be36f974a.jpg)

This page lets the user sign up and includes the option to sign up as a founder or an investor. Every field in a mandatory field. It takes user to a form for registering a new user in the system which has following fields:
1.	First Name (String)
2.	Last Name (String)
3.	LinkedIn Profile Link (String)
4.	E-mail Address (String)
5.	Mobile Number (String)
6.	Password (Alphanumeric)
7.	Re-enter Password (Alphanumeric)
8.	Type (Drop-down)
9.	Register Button

* <code>First Name</code>: User enters their first name.
* <code>Last Name</code>: User enters their last name.
* <code>LinkedIn Profile Link</code>: User enters the link to their LinkedIn Profile in the form of url.
* <code>E-mail Address</code>: User enters their e-mail address.
* <code>Mobile Number</code>: User enters their mobile number.
* <code>Password</code>: User sets a password for their account.
* <code>Re-enter Password</code>: User re-enters the already entered password for their account.
* <code>Type</code>: It allows the user to choose from two options: Founder and Investor.
* <code>Register Button</code>: After the user enters their data, they can click on this button to create their account.

# Sign In Page

![sign in page](https://i.pinimg.com/564x/71/b9/e9/71b9e96994cdeeadcb3390d7983468f3.jpg)

This page lets the user sign in with the email they have registered with during the time of sign up. To sign in, the page will have the following fields:
1.	E-mail Address (String)
2.	Password (Alphanumeric)
3.	Remember me (Checkbox)
4.	Sign In Button
5.	Sign Up Link

* <code>E-mail Address</code>: The is a mandatory field where the user needs to enter the e-mail address which they entered during the time of sign up.
* <code>Password</code>: The is a mandatory field where the user needs to enter the password which they entered during the time of sign up.
* <code>Remember me</code>: This is an optional field and user may or may not choose to tick. On ticking, the website will remember the user’s e-mail address and password the next time the user sign in.
* <code>Sign In Button</code>: After filling the fields, the user needs to click this button to redirect to the respective page (founder/investor).
* <code>Sign Up Link</code>: If a user has not created an account on the website yet, they can click on this link to sign up.
 
# Business Idea Page

![business idea page](https://i.pinimg.com/564x/b0/30/18/b0301826ef3a4d61f2d6bf9e4b997ad5.jpg)

This page is only shown to the founders who want to start their business and raise funds for their company. The main components included in this page are:
1.	Company Name (String)
2.	Tags (Drop-down)
3.	Business Idea (String)
4.	Upload Image Button
5.	Submit Button

* <code>Company Name</code>: Founder needs to enter the company name for their business idea.
* <code>Tags</code>: The founders are provided with a particular set of tags. These tags will be help the investors find the companies of their interest. Following are the tags options:

      Automotive
      Banking
      Financial Service
      Cement
      Chemicals
      Conglomerates
      Consumer Durables
      Consumer Non-Durables
      Engineering
      Food & Beverage'
      Technology
      Manufacturing
      Media
      Metals & Mining
      Oil & Gas
      Pharmaceuticals
      Real Estate
      Services
      Telecom
      Tobacco
      Utilities
      Miscellaneous
* <code>Business Idea</code>: The founder can write a brief description about their business idea.
* <code>Upload Image Button</code>: This button enables the founders to upload their company logo as an image file.
 
# Investor Dashboard Page
This page is only shown to the investors who are interesting in investing in a business. They’ll be shown with a stack of cards which they can left or right swipe. Left swipe means the investor doesn’t want to invest whereas right swipe means the investor finds the business interesting and is interested in investing in the same. We have included the feature for reviewing the cards later if the investor is unsure which can be achieved by swiping the card down.
The card will display the following information:
1.	Company Name
2.	Tags
3.	Company Logo
4.	Business Idea

* <code>Company Name</code>: The company name entered by the founder is displayed here.
* <code>Tags</code>: The tags which the founder selected during the submission of their business idea is shown here.
* <code>Company Logo</code>: The company logo uploaded by the founder is displayed here.
* <code>Business Idea</code>: The business idea descried by the founder is displayed here.
 
# Tags Filter Page

![tags filter page](https://i.pinimg.com/564x/b0/34/63/b03463e8ee1d93f01e0d442bd523d634.jpg)

This page is only for investors and is shown before the investor dashboard page. This page gives the feature for the investors to select the tags which will filter the cards. Only the cards having the tags selected by the investor will be shown. 
1.	Tags
2.	Submit Button

* <code>Tags</code>: Following are the tag options:

      Automotive
      Banking
      Financial Service
      Cement
      Chemicals
      Conglomerates
      Consumer Durables
      Consumer Non-Durables
      Engineering
      Food & Beverage'
      Technology
      Manufacturing
      Media
      Metals & Mining
      Oil & Gas
      Pharmaceuticals
      Real Estate
      Services
      Telecom
      Tobacco
      Utilities
      Miscellaneous

* <code>Submit Button</code>: After selecting the appropriate tags, investor will click on this button to redirect to the investor dashboard page.

# Founder Dashboard Page

![founder dashboard page](https://i.pinimg.com/564x/e4/03/4f/e4034f5c0d8f7b17cb0ec417a36c9891.jpg)

This page will be shown when the founder will submit the details about their start up.
 
# Error Page

![error page](https://i.pinimg.com/564x/70/0f/4a/700f4a423c2b4f7489f7adb73e57db64.jpg)

This is the error page showing the error 404 message whenever error 404 has been encountered.
 
# Settings Page

![settings page](https://i.pinimg.com/564x/18/1d/f8/181df8a0bd6c25ff3874f366c0e99c2a.jpg)

This is the page when the user, be it founder or investor, can view their basic information. It displays the following fields:

1.	Name
2.	E-mail ID
3.	Contact Number
4.	User Type

* <code>Name</code>: Displays the first name of the user.
* <code>E-mail ID</code>: Displays the e-mail address of the user which they entered while creating account.
* <code>Contact Number</code>: Displays the contact number of the user which they entered while creating account.
* <code>User Type</code>: Displays the user type i.e. Founder or Investor.


# Privacy Page

![privacy page](https://i.pinimg.com/564x/a0/07/8e/a0078e5ff1719ddf13c3ee76b8fd4907.jpg)

This page allows the user to reset their password. The page includes the following fields:

1.	Password (Alphanumeric)
2.	Confirm Password (Alphanumeric)
3.	New Password (Alphanumeric)

* <code>Password</code>: Here the user enters the password they entered during the time of sign in which needs to be reset.
* <code>Confirm Password</code>: Here the user re-enters the password entered in the password field.
* <code>New Password</code>: Here the user needs to enter the new password that they want. This new password cannot be the same as the old password. It will be used the next time the user tries to sign in to their account.
