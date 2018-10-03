# Edge Server
An edge server is any server that resides on the **edge** of the service, within a Microservices word is intended to handle all the incoming request and adding some logic that should be applicable for all the services behind it. Common use cases for edge servers are:

- Authentication
- Authorization
- Filters to deal with CORS `https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS`

The idea is to avoid having duplicated logic and instead centralize all this code in only one place as the following image shows:

![Edge Server](https://s3.amazonaws.com/images-for-github/Edge+Server.jpg)

For more information about Edge Servers check this [5 minutes lecture.](https://www.safaribooksonline.com/library/view/software-architecture-with/9781788992992/40ec525a-85b1-4078-8c31-314cc47c8a19.xhtml)