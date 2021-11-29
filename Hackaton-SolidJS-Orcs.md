## Solid Orc Team
![image](https://user-images.githubusercontent.com/91898870/143840953-4b3368db-2b8f-4c08-b5bc-9ac899d30b16.png)
![image](https://user-images.githubusercontent.com/91898870/143836284-2ed6f486-c061-4bb3-b12d-d7ffb5283bb7.png)

[solid.deriv.api.com](https://api-deriv-com-solidjs-git-fork-hubert-deriv-home-a3bff2-reza-fs.vercel.app/)

## Why Solid-JS

https://dev.to/this-is-learning/javascript-framework-todomvc-size-comparison-504f


![image](https://user-images.githubusercontent.com/91898870/143830985-89db0403-677d-448c-8588-171a4cb2eedd.png)

Svelte: best on small project, solid-js, preact (decent at small and medium and large), preact (winner at the largest projects)


## What is Solid-JS

![image](https://user-images.githubusercontent.com/91898870/143831501-34d80645-958b-4c3c-9b7c-54b3a1dbc7dc.png)


## Tailwind

A utility-first CSS framework packed with classes like flex, pt-4, text-center and rotate-90 that can be composed to build any design, directly in your markup.
![image](https://user-images.githubusercontent.com/91898870/143839020-c073fdba-7bcd-46dd-b76d-cbd2bb474bed.png)



## Model Based Testing
[Deriv API State Machine](https://github.com/mamali-fs/api-deriv-com-solidjs/blob/master/cypress/support/machine_blueprints/derivApiMachine.js)
```javascript
export const derivApiMachine = (initial = 'home') => ({
  id: "current_api_deriv_com",
  initial,
  on: { CLICK_PLAYGROUND: "playground", CLICK_DOCUMENTATION: "documentation" },
  states: {
    documentation: {
      on: { ...documentationNavigationEvents },
    },
    registration: {
      on: { ...documentationNavigationEvents },
    },
    guide: {
      on: { ...documentationNavigationEvents },
    },
    playground: {
      on: { CLICK_HOME: "home", CLICK_DOCUMENTATION: "documentation" },
    },
    home: {
      on: { CLICK_PLAYGROUND: "playground", CLICK_DOCUMENTATION: "documentation" },
    },
    faq: {
      on: { ...documentationNavigationEvents },
    },
    jsonSchemas: {
      on: { ...documentationNavigationEvents },
    },
    bugBounty: {
      on: { ...documentationNavigationEvents },
    },
  },
});
```

## Cypress End to End testing:

`npm run e2e`

![image](https://user-images.githubusercontent.com/91898870/143843122-785a422b-d28d-4d5e-af07-e1f9da007aac.png)



## Image snapshot test example:
![image](https://user-images.githubusercontent.com/91898870/143831895-c6d49ffc-0bfd-49a7-9e50-fa6fd5c64398.png)

## Performance Tests (Lighthouse, Accessibility)
![image](https://user-images.githubusercontent.com/91898870/143841407-19375eec-cf7d-404a-9ca8-0df9dfebb1be.png)


## What have we learned:
- "Solid more react than react itself" (quotes from our team and the internet :)
- tailwind makes code a bit messy but it is easy to handy and readable
- model based tests are easy to write and update and help describing complex app structure and automatically generate all possible tests paths

## Plans for the future:
- it can be more fun and more engaging if we code together in one or two days instead of separating project to tasks and work on it individually



