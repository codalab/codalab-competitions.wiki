# How to create your first competition on Codalab

### It’s free and easy!

Organizing a challenge allows you to crowd-source the most difficult machine learning problems. It is also [an excellent way to learn data science](https://towardsdatascience.com/designing-a-data-science-competition-is-an-excellent-way-to-learn-69e6fd582702). This short hands-on tutorial will give you everything you need to create your first competition — as early as today!

### Why Codalab?

Codalab is an [open-source](https://github.com/codalab/codalab-competitions/) web platform hosting data science competitions. This means that you can set up your own instance of it, or use the main instance on [codalab.lisn.fr](https://codalab.lisn.fr/). Codalab puts an emphasis on science and each year hundreds of challenges take place on it, pushing the limits in many areas: physics, medicine, computer vision, natural language processing or even machine learning itself. Its flexibility allows to solve a wide variety of tasks!

**Once you have an account, you can already publish your first competition! The only limit is your imagination.**

# Get started

To create your first machine learning challenge, all you need to do is to upload a **competition bundle**. A competition bundle is a ZIP file containing all the pieces of your competition: the data, the documentation, the scoring program and the configuration settings.

Let’s start from an example; it’s the easiest way. Here is the competition bundle of the _Iris Challenge_, based on the famous Fisher’s dataset; simply click on that link: [Iris Competition Bundle](https://github.com/codalab/competition-examples/tree/master/basic-competition-bundles/Iris).

Now just upload the file named “[iris_competition_bundle.zip](https://github.com/codalab/competition-examples/blob/master/basic-competition-bundles/Iris/iris_competition_bundle.zip)” into Codalab as following:

![tuto2](https://user-images.githubusercontent.com/11784999/198038415-4909cad2-48d8-4982-a40c-7fd7c3960187.png)

_Go to “My Competitions”, then “Competitions I’m Running” and finally “Create Competition”_

![tuto3](https://user-images.githubusercontent.com/11784999/198038421-2514ee10-5452-4bfc-a9a5-ba15d684b0a7.png)

_That’s it! Your competition is ready to receive submissions._

# Customize your competition

> That’s cool and all… but I just re-created the Iris Challenge. I want to design my own task with and include my awesome dataset! — You

To customize your competition, you need to change the files contained in the bundle and re-upload it. Let’s have a closer look at what’s inside the bundle.

### HTML files

The HTML files define the various pages that participants can see when going to your competition. Use them to provide the documentation and the rules, as well as any information you find important.

![tuto4](https://user-images.githubusercontent.com/11784999/198038935-0c775173-db11-4aee-95f9-2a1df76ee823.png)

_Main page of the Iris Challenge. The web pages are defined by the HTML files from the bundle._

### Logo

Replace "_logo.png_" by your awesome logo!

![tuto5](https://user-images.githubusercontent.com/11784999/198039117-b6fc9d3d-a03e-4445-932d-26b297880e24.jpeg)

_"logo.png" from Iris Competition Bundle_


### Data

If you are designing a machine learning problem, it is likely that you have data. The **public data** (or input data) folder is for the data that the participants will access, and the **reference data** folder is for the ground truth, usually the labels from the testing set that you want to keep secret. You can use the same data format as the one of the provided example, or any other format you like. To ensure compatibility, you’ll need to update the scoring program — we’ll talk about it in the next section.

_If your problem doesn’t involve data, don’t worry! Codalab is flexible and allows to define your problem as you want (e.g. reinforcement learning tasks)._

### Ingestion and scoring programs

Ingestion and scoring programs are the main pieces of code of your competition: they define the way submissions will be evaluated. If you want to allow only **result submissions**, then you only need the scoring program; the ingestion program is useful for **code submissions**.

- Ingestion program: defines how to train the models and save their predictions.
- Scoring program: defines how to compare the predictions with the ground truth.

### Starting kit

If you have already joined a challenge as a competitor, you know how important it is to have a good starting kit. Here you just include everything needed by the participants to easily dive into your challenge: some example submissions, Jupyter notebooks, etc. They’ll be able to download it from the web page "_Participate > Files_".

![tuto6](https://user-images.githubusercontent.com/11784999/198039868-8737180e-c27c-4ca4-84f2-82e980653058.png)

_Users can download the Starting Kit from the web page “Participate > Files”_

### The competition.yaml file

Last but not least, the [competition.yaml](https://github.com/codalab/competition-examples/blob/master/basic-competition-bundles/Iris/iris_competition_bundle/competition.yaml) file defines the **settings** of your challenge. The title, description, Docker image (_simply put a DockerHub name and the submissions will run inside it_), dates, prizes and so on.



# Edit an existing competition

Your competition is up and running! However, you wish to edit it. It is still possible. As an administrator of your own challenge, you have access to the "_Edit_" menu; click on the button as following:

![tuto7](https://user-images.githubusercontent.com/11784999/198040547-672b25cb-80f0-42c3-84b9-7f1821a3eee5.png)

_Admin features include editing an existing competition_

You’ll then access a panel where you can edit every setting. If you wish to change the dataset or the scoring program, you’ll firstly need to upload the new version from the "_My Datasets_" page.

# To go further

Congratulations! You know how to create a competition on Codalab! However, we barely scratched the surface of all the possibilities offered by the software. To learn more, you can refer to [Codalab’s Wiki](https://github.com/codalab/codalab-competitions/wiki). You’ll for instance learn how to link your personal compute workers (CPU, GPU) or how to define complex leaderboards with multiple criteria. You can even join the effort and develop your own features!

![tuto8](https://user-images.githubusercontent.com/11784999/198040895-b8aba99f-e1c7-4823-91f1-fafa9f810d81.png)

---

_[Read this tutorial on TowardsDataScience](https://towardsdatascience.com/how-to-create-a-competition-on-codalab-85d69580f9c8)_