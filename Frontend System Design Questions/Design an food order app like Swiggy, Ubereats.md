# Design an food order app like Swiggy, Ubereats

This question was asked in [JioCinema's frontend interview.](https://leetcode.com/discuss/post/4569790/viacom18-jiocinema-sde-2-frontend-offer-inn73/)

Providing the food ordering experience at the fingertips of customers and offering a wide selection of restaurants and cuisines to choose from is not a piece of cake to design and engineer.

It requires solving lots of challenges to ensure a seamless and efficient process, such as integrating with multiple restaurant systems, managing logistics, and ensuring timely deliveries.This is the complete food ordering flow from a business perspective.

This is the complete food ordering flow from a business perspective.

A complete food order flow is composed of multiple apps, each of which has different roles and is individual but dependent on each other.

Looking at the flow I have broken down the complete process into four apps:

**Admin App:** A web application that the company admins will use to onboard entities like restaurants.

**Restaurant/Vendor App:** A web or mobile app that the registered entities can use to manage the menus, outlet details, inventory, delivery range, etc., and also to receive order details and track earnings.

**Customer App:** A web or mobile app that customers will use to search, filter, place, and track the order.

**Delivery App:** A mobile app that the delivery boys will use to register, receive information about order assignments, complete orders, and monitor earnings.

![Related Image](../public/assets/food-ordering-complete-architecture1.png)

While it is not feasible to design each of the apps, we are going to discuss the design of the two apps: the restaurant/vendor app and the customer app.

The admin app is going to be designed separately, and the delivery app will be covered when we design a ride-sharing service app.

## Requirements
Here we will see how to design the prominent features of an online food ordering app.
- The core of the customer app includes things like restaurant searching, listings, and menu listings.
- Menu app that is designed for restaurants for real-time updates and inventory management.
- Discuss handling CAPRD (Confirm, Arrive, Pickup, Reached, Deliver) flows, which are common for restaurants, customers, and delivery agents.

We will discuss designing the frontend of the web application only.

## Ensure
- The app is loading fast to provide the best user experience in emerging markets such as India, Brazil, and Indonesia. Additionally, the web app should be optimized for low-bandwidth connections often found in these markets.
- The menu service should be real-time, and it should reflect on the customer app as soon as any changes are made.
- Make sure the web app can be converted to PWA to provide a native-app experience on mobile devices.

While designing this, we will keep our focus on the two major things.
- We'll assume that a single company is responsible for creating all of the apps and that they are all part of the same family. Thus, we will discuss things like a consistent design system, a seamless user experience, and shared resources. And also focus on developer productivity, testing, and deployment strategies.
- Each app will be used on the browser of the desktop, tablet, and mobile, as well as be used as a PWA; thus, our design should be within these boundaries.

Once the individual app designs are done, we will proceed to the overall architecture of the system.

## Customer App
### Rendering
The customer app will rely heavily on SEO for easy discoverability, increased organic traffic, and user engagement. It is obvious, so we have to go with the server-side rendering.

You can use any server-side rendering JavaScript framework. UberEats initially used [React-native for the web](https://www.uber.com/en-IN/blog/uber-eats-com-web-app-rewrite/), then [Preact](https://preactjs.com/), and currently uses [Fusion.js](https://fusionjs.com/).

> Similary, Swiggy uses React for the web and React Native for their mobile apps.
One advantage of using React is that the engineering resource can be efficiently utilized, as the React engineer can be utilized for React-Native development and vice versa with little learning curve. 

All of them do the server-side rendering, where the HTML is generated along with the CSS and the inline script, which provides fast loading times. Fast booting is essential for the best experience and reducing bounce time.

Including the CSS and script as part of the generated HTML helps with faster parsing and execution by the browser. This works really well on the slower network, as there is no need to wait for the additional resources to be downloaded to start the rendering.

For example, UberEats has decided to avoid client-side updates that require heavy library usage and has decided to move them to the server side. All the date and time manipulation that required momentjs (Moment.js itself is 280.9 kb), after including the timezone library, it increases to 467.6kb. All the date-related processing is now done on the server side and comes as part of the response.

Along with this, on the restaurant and menu listing pages, the HTML is generated with the skeleton UI, which is then hydrated progressively once the JavaScript bundle is loaded. This helps to have faster SSR along with the benefits of a client-side experience like lazy loading and pagination.

There is no hard-and-fast rule on deciding if you want to do full SSR or partial SSR with progressive hydration. Both can be equally blocking; as for the client-side rendering, we have to download the JavaScript bundle, parse it, make the API call, and then hydrate the UI with the data.

Similarly, for the SSR, if the network is flaky, we can get a delayed response, and the user will blank out until that period.

To address this, UberEats made a decision where they decided to defer making the API request from the client side that takes more than 500 ms to load on a slow 2G network; in that case, they do full SSR of the content.

Swiggy, on the other hand, passes the links to the page in the API response of the restaurant search, which directly opens the SSR-generated page.

```js
link: "swiggy://explore?query=Domino%27s%20Pizza&metadata=%7B%22type%22%3A%22RESTAURANT%22%2C%22data%22%3A%7B%22parentId%22%3A2456%2C%22primaryRestaurantId%22%3A24463%2C%22cloudinaryId%22%3A%22sxkkygjqz7e8mad1qnvw%22%2C%22brandId%22%3A2456%2C%22dishFamilyId%22%3A%22846647%22%2C%22enabled_flag%22%3A1%7D%2C%22businessCategory%22%3A%22SWIGGY_FOOD%22%2C%22displayLabel%22%3A%22Restaurant%22%7D&marketplace=%7B%22marketplaceId%22%3A%22SWIGGY%22%2C%22businessLineId%22%3A%22FOOD%22%7D",
```

On the restaurant listing page, the page can be SSR generated with the skeleton UI and then hydrated and further lazy loaded like Zomato does, or it can be partly generated on the server and then lazy loaded with the skeleton UI and then hydration of the UI like Swiggy does.

The skeleton UI helps to mitigate the cumulative layout shift, which is an important metric of the core-web vitals that affects SEO.

For the menu pages, they have to be rendered with selective hydration as the menus are dynamic and will be constantly updated to reflect the case, if the inventory has gone out of stock, if the restaurant is not accepting orders, etc.

Also, the menu list will be different for the same restaurant in different outlets, so dynamically updating them with client-side rendering will be the best option.

Often, the progressive hydration also leads to bottlenecks as the dependency on the framework increases. For example, as React uses a virtual DOM, it has to first generate the UI tree to populate the data in it for the components. If the bundles are split, this will keep other components in the pipeline so that their UI tree can be generated.

One way it can be improved is by using server-side streaming, in which rather than pulling the raw data and then rendering the HTML on the client side, we can send partly generated HTML to the client that can show it as its own.

This works great where there is no JavaScript dependency for the event listeners like the way Swiggy does; on the click of the item, it just redirects to the link. Nextjs provides support for it. Read more about server-side streaming.

> JavaScript dependency can also be handled with server-side streaming by passing an inline vanilla script, and the script accesses the data from local storage or cookies.

As this web app has to be used as a PWA as well, we can make use of the service workers for client-side caching of the common JavaScript bundles, external CSS, and assets so that the app works smoothly for repeated visitors on the flaky network.

These decisions on how to do the SSR come from multiple feedbacks, experiments, and long-term usage of the app. What we have discussed is based on the experience of how the above three industry giants have strategized rendering over a period of time.
