
## Identifying Test items 
- Has it's been shown, Group 10 will be developing a Social platform dedicated to houseplans. In this part of the document, we'll be identifying what our test items in this section. A test item is any characteristic of the system that is to be subject to testing by part of the Group, these can vary from size to scope within the project, but here we'll be laying down a list of what we plan on having as the most important test items to ensure that the project is well developed. 


<details>
<summary> Input validation </summary>
 
- Valid Inputs: Test with valid inputs within the acceptable range.

- Boundary Values: Test with values such as non strings, where strings are expected, or others that you might see causing problems and see how the program behaves. It should be able to handle these cases.

Invalid Inputs: Test with invalid inputs for methods you create.

</details>

<details>
<summary> Performance and Load testing </summary>
 
- Response time : This program aims to be able to hold multiple users at a time, each of them making various consultations to the server and interactions with the system continuously.

- Load Handling: Test the program's response under a large amount of simultaneous user scenarios. 

</details>


<details>


## Features to test

<details>
<summary> Why were the test items chosen </summary>

- The features to test  have been identified in the " Identifying Test items " section, however here we will be giving the reason as to why they must be tested.

The why these items need to be tested goes over topics of functionality. If any of the test items  are not working as intended, the program will not be working as intended, and thus, it'll be considered a failure to deliver a viable product by the part of Group 10. We aim for excellency in our work and will strive to achieve it. 

the bugs in our program should be kept to a minimun and even if not a lot of optional features are offered, the ones that are should be working fully as intended. 
</details>

## Features not to test

<details>
<summary> Exceptions to testing </summary>

- While in software development, most aspects benefit form a certain level of testing there are a few exceptions.
 

- Trivial or Self-Evident Features: Certain straightforward functionalities are not necessary to test. for example, don't make tests to see if your calculator can correctly perform additions of "2+2". Also don't make tests that are significantly smaller than the necessary, for example, don't test if a user can add 10000 plants to their homepage, realistically this will not happen.

- Static components : there is no need to test static variables, or enums; 

- Features with Known and Documented Behavior : If a component in your design is clear and well defined, the effort to test it significantly lowers. This is due to the coder being able to see clearer the behavior of his design. 
 
</details>
