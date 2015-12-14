This following section describes the practises and conventions in Sitecore Modular Architecture and exemplified in Habitat. It describes some of the underlying fundamentals of the architecture and tries to describe the reasoning behind it.  

In the subsequent sections there are a number of recommended practises and conventions all individually explained. Each practise is described in the following format:  
  
**What?**  
What does the practise cover in a short and concise description.  
  
**Why?**  
What is the reasoning behind the practise, to make you understand why you should adopt it.  
  
**How?**  
How is the practise applied within your Sitecore solution and in the Sitecore Solution Framework.  

### Terms

* **Data template**: A Sitecore template used as a base template for page types or content types. Only contains field and is prefixed with "_"  
* **Feature**: A set of cohesive functionality all focusing a single purpose or business requirement  
* **Module**: A package of a feature  
* **Domain**: The business area with the solution covers  
* **Business logic**: Functionality focused on solving business goals  
* **Functionality**: Internal or user-oriented operations in a feature  
* **Project**: The combination of features and functionality for typically a single brand. Could be a single site in a multi-site solution.
* **Solution**: The combined collection or features and projects in a multi-site solution  
* **Dictionary**: The repository for small text snippets  
* **Component**: An element on a page. A rendering or similar.  