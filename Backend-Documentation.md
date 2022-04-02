## **Fundr – API Documentation**

#### **ENDPOINT:**  api/signup

- **Register as a Founder/Investor**

**Method:** 
- POST


**Fields:**
| Key | Description | Type | Required |
| --- | --- | --- | --- |
| Name | Actual Name | string | yes |
| Username | Username | string | yes |
| Password | password | string | yes |
| Mobile | Mobile Number | string | yes |
| UserType | Type of the User | string | yes |


**Sample Request:**

{

&quot;name&quot;: &quot;DhairyaPatel&quot;,

&quot;username&quot;: &quot;dhairya123@gmail.com&quot;,

&quot;password&quot;: &quot;pass123&quot;,

&quot;mobile&quot;: &quot;99897838268&quot;,

&quot;usertype&quot;: &quot;I&quot;

}

**Sample Response:**

  - **Success:**

{

&quot;message&quot;: &quot;Signed up successfully.&quot;,

&quot;status&quot;: &quot;200&quot;

}

#### **ENDPOINT –** api/signin

- **Log into the application**

**Method:** 
- POST

**Fields:**
| Key | Description | Type | Required |
| --- | --- | --- | --- |
| Username | Username | string | yes |
| Password | password | string | yes |


**Sample Request:**

{

&quot;username&quot;: &quot;dhairya123@gmail.com&quot;,

&quot;password&quot;: &quot;pass123&quot;

}

**Sample Response:**

  - **Success:**

{

&quot;message&quot;: &quot;Signed in successfully.&quot;,

&quot;status&quot;: &quot;200&quot;

}

#### **ENDPOINT –** api/auth/postpitch

- **As a Founder, add a pitch for your company**

**Method:** 
- POST

**Fields:**
| Key | Description | Type | Required |
| --- | --- | --- | --- |
| company_name | Name of the company | string | yes |
| description | short description | string | yes |
| image_url | url of logo | string | yes |
| tags | comma seperated tags for the company | string | yes |


**Sample Request:**

{

&quot;id&quot;: &quot;0&quot;,

&quot;company\_name&quot;: &quot;Nidera&quot;,

&quot;image\_url&quot;:

&quot;https://www.google.com/url?sa=i&amp;url=https%3A%2F%2Fwww.brandsoftheworld.com%2Flogo%2Fnidera&amp;psig=AOvVaw1nkVVKEnyrcGGb0LwVHUC7&amp;ust=1644094107900000&amp;source=images&amp;cd=vfe&amp;ved=0CAsQjRxqFwoTCLDCpP315vUCFQAAAAAdAAAAABAD&quot;,

&quot;description&quot;:

&quot;Nidera provides financial independence to Generation Z. Nidera allows children to make payments on their own, saving parents the inconvenience of handing them cash or a debit/credit card. Have the flexibility of paying anytime, anyplace without a bank account, with safety and security, while also providing children with financial freedom in a regulated manner. Manage your finances, save money, and earn incentives on every purchase. Nidera offers a limitless number of cards to improve your online and smartphone buying experience. Our goal is to move the smart generation away from cash and toward digital. From ordering your favourite burgers to purchasing gifts for friends, parents, or those special ones (shhhh - we got it for you), the possibilities are limitless&quot;

}

**Sample Response:**

  - **Success:**

{

&quot;message&quot;: &quot;Pitch added successfully.&quot;,

&quot;status&quot;: &quot;200&quot;

}

#### **ENDPOINT –** api/auth/getpitch

- **Retrieve Details of various pitches**

**Method:** 
- GET

**Fields:**
| Key | Description | Type | Required |
| --- | --- | --- | --- |
| Id | Name of the company | string | no |
| company_name | short description | string | no |
| tags | comma seperated tags for the company | string | no |


**Sample Request:**

{

&quot;message&quot;: [

{

&quot;Id&quot;: &quot;0&quot;,

&quot;ImageUrl&quot;: &quot;https://www.google.com/url?sa=i&amp;url=https%3A%2F%2Fwww.brandsoftheworld.com%2Flogo%2Fnidera&amp;psig=AOvVaw1nkVVKEnyrcGGb0LwVHUC7&amp;ust=1644094107900000&amp;source=images&amp;cd=vfe&amp;ved=0CAsQjRxqFwoTCLDCpP315vUCFQAAAAAdAAAAABAD&quot;,

&quot;CompanyName&quot;: &quot;Nidera&quot;,

&quot;Description&quot;: &quot;Nidera provides financial independence to Generation Z. Nidera allows children to make payments on their own, saving parents the inconvenience of handing them cash or a debit/credit card. Have the flexibility of paying anytime, anyplace without a bank account, with safety and security, while also providing children with financial freedom in a regulated manner. Manage your finances, save money, and earn incentives on every purchase. Nidera offers a limitless number of cards to improve your online and smartphone buying experience. Our goal is to move the smart generation away from cash and toward digital. From ordering your favourite burgers to purchasing gifts for friends, parents, or those special ones (shhhh - we got it for you), the possibilities are limitless&quot;

}

**Sample Response:**

  - **Success:**
],

&quot;status&quot;: &quot;200&quot;

}