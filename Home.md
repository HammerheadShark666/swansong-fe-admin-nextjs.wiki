### SwanSong CMS Front End (Next.js)

The SwanSong site provides the front end to the SwanSong CMS, giving users the ability to manage the SwanSong CMS data.

The project is developed using the [Next.js](https://nextjs.org/) library.  

Other libraries used are:

[Zod (schema validation)](https://zod.dev/)  
[React-hook-form (form library)](https://react-hook-form.com/)           
[Flowbite-react (components)](https://flowbite-react.com/)       
[Tailwind (css)](https://tailwindcss.com/)       
  
The project is made up of the following areas:

- [Register](./Register)
- [Forgotten Password](./Forgotten-Password)
- [Login](./Login)
- [Home](./Home-Page)
- [Albums](./Albums)
- [Artists](./Artists)
- [Members](./Members)
- [Look Ups](./Look-Ups) 

### Api

The project makes calls to the [SwanSong Api](https://github.com/HammerheadShark666/swansong-api/wiki).

### Hosting

The SwanSong CMS site is hosted on Azure, within an app service. 
 
Images are retrieved from Azure Storage Containers.

### CI/CD 

The CI/CD process is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The merge to main triggers the ci/cd pipeline workflow to build and deploy the project to the Azure App Service **prod-app-swansong-admin-nextjs**. 

### Code
[swansong-fe-admin-nextjs](https://github.com/HammerheadShark666/swansong-fe-admin-nextjs)
The pipeline workflow file can be found at [swansong-fe-admin-nextjs](https://github.com/HammerheadShark666/swansong-fe-admin-nextjs/blob/main/.github/workflows/main_swansong-fe-admin-nextjs.yml)

### Completed Pipeline Workflow
 
<img src="https://github.com/user-attachments/assets/008a85f9-ce38-4032-9c8c-9c24a26380ab" width="700"/>