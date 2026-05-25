# How to connect and sync Bryntum Gantt to Microsoft Planner

Code modified from Bryntum blog post: [How to connect and sync Bryntum Gantt to Microsoft Project](https://bryntum.com/blog/how-to-connect-and-sync-bryntum-gantt-to-microsoft-project/)

Added:
- assignments 

## Assignment sync

This version also loads and syncs task assignments:

- Dataverse `msdyn_projectteams` records are loaded as Bryntum resources.
- Dataverse `msdyn_resourceassignments` records are loaded as Bryntum assignments.
- The Gantt shows an **Assigned** column using Bryntum's `resourceassignment` column.
- Creating or removing an assignment in the Gantt persists to Dataverse using the Project schedule API operation set flow.

The Bryntum assignment mapping is:

```js
{
    id       : assignment.msdyn_resourceassignmentid,
    event    : assignment._msdyn_taskid_value,
    resource : assignment._msdyn_projectteamid_value,
    units    : 100
}
```

When creating an assignment, the schedule API requires `msdyn_name` as well as the project, task, and project team lookup fields.

You’ll need Node.js version 18+ for Vite to work. 
Install the Vite dev dependency by running the following command: 

```sh
npm install
```

Install the Bryntum Gantt component by following [step 1](https://bryntum.com/products/gantt/docs/guide/Gantt/quick-start/javascript-npm#access-to-npm-registry) and [step 4](https://bryntum.com/products/gantt/docs/guide/Gantt/quick-start/javascript-npm#install-component) of the [vanilla JavaScript with npm setup guide](https://bryntum.com/products/gantt/docs/guide/Gantt/quick-start/javascript-npm).

## Running the app

Run the local dev server using the following command:

```sh
npm run dev
```
