# ⚒️ HTTPie and Credentials

You have a couple of options at this point.  If you've already got Node and Python 3.3 installed on your system, you can do the exercises right on your local system, which gives you the ability to tweak them and play with them as you wish into the future.  The GitPod option makes it possible to just start up a development environment with a single click and get right to the exercises.  You'll get enough time to do either in the workshop.

**Objectives**
In this step, we will:
1. [Set up IDE](#1-setup-ide) 
2. [Set up credentials](#2-set-up-credentials) for httpie and @astrajs
3. [Verify Credentials](#3-verify-credentials) with HTTPie

---

## 1. Setup IDE

***IMPORTANT!** Don't forget to save when making code changes in your IDE or you might not get expected results.*

To code during the workshop you can either use **your laptop** or the **Cloud-based IDE** Gitpod with everything installed.

### Choose **ONE** of the following (GitPod or Local):

---

### GitPod

<details>
  <summary>
    <strong>GitPod online IDE (recommended)</strong>
    <p><i>Here we explain the Gitpod way</i></p>
  </summary>

  > Gitpod is a cloud based IDE based on **Eclipse Theia** very similar to VSCode. You need to authenticate with your **Github** account and GitPod will initialize your workspace, building the solution. To initialize your environment follow the instructions below.
  > 
  > ✔ Open a new tab in your browser and paste in the following partial URL. Do not submit the page just yet.
  > #### 📘 URL to copy
  > ```shell
  > gitpod.io/#
  > ```
  >
  > ![Paste in Gitpod url](https://github.com/synedra-datastax/ExploringStargate/blob/master/tutorial/gitpod-paste-in-gitpod-url.png?raw=true)
  > 
  > ✔ Now, go to **YOUR** ExploringStargate repository and copy its URL.
  > 
  > ![Copy your repo](https://github.com/synedra-datastax/ExploringStargate/blob/master/tutorial/gitpod-nav-to-your-repo.png?raw=true)
  >
  > ✔ Finally, paste your repo URL at the end of the gitpod URL combining the two and hit `enter` to submit the page.
  >
  > ![Gitpod full url](https://github.com/synedra-datastax/ExploringStargate/blob/master/tutorial/gitpod-full-url.png?raw=true)
  >
  > Once started your page should look something like this.
  >
  > ![Gitpod full url](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-launch.png?raw=true)
  >
  > _Notice the blue cube. You may also see some messages about downloading images. It might take a minute for the environment to startup, but if you are seeing this you should be good to go. Move on to the next step._
</details>

### Local install

<details>
  <summary>
    <strong>Local IDE</strong>
    <p><i>Here we explain how to work locally</i></p>
  </summary>

  > ```diff
  > + We assume people working locally are not beginners
  > + They should be autonomous to install a development > environment.
  > ```
  > 
  > Here are the tools you need:
  > - [x] [NodeJS 12.x+](https://nodejs.org/en/download/)
  > - [x] [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  > - [x] An IDE like [Visual Studio Code](https://code.visualstudio.com/Download) or [Jetbrain WebStorm](https://www.jetbrains.com/webstorm/download/#section=mac) or [Atom](https://atom.io/)
  > 
  > ✔ Clone **_your_** `BattleStax` repository to localhost, use the following command in your terminal to do so:
  > 
  > #### 📘 Command to execute
  > ```shell
  > git clone git@github.com:[your_github_id]/battlestax.git
  > ```
  > ✔  Move to the proper directory
  > #### 📘 Command to execute
  > ```shell
  > cd battlestax
  > ```
  > ✔ Install Battlestax Dependencies. These are specified in the `package.json` file.
  > 
  > #### 📘 Command to execute
  > ```shell
  > npm install
  > ```

</details>



## 2. Set Up Credentials

### ✅ Step 1a: Go back to the [**Astra** UI](https://astra.datastax.com) and click the **`CONNECT`** button on the line for the database you just created.
This will bring you to the `Connect` page.

![image](https://user-images.githubusercontent.com/77410784/110701039-853ebb80-81a5-11eb-8a5f-1d6801932321.png)

