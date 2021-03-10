# ⚒️ Create your Astra instance
### Exercise time: _~10 minutes_

**Objectives**

In this step, we will:
- Create an Astra database to store data

**We will cover:**

1. [Register and Sign In to Astra](#1-register-and-sign-in-to-astra)
2. [Configure and create your database](#2-configure-and-create-your-database)
3. [Activate Cassandra awesome](#3-activate-cassandra-awesome)

One of the first things we need to do is hook up the "plumbing" of our application to talk to our back-end services, namely, our Cassandra database with **Astra**. Once this is in place, we are connected and ready to go with the services we need to power our app.

We will be making use of the Document API and REST API to connect to our **Astra** database. The **Stargate** API framework allows developers the freedom to access **Astra** with a variety of APIs.  The REST and GraphQL APIs make it easy to interact with standard Cassandra databases. **With the Document API, you can save and search schemaless JSON documents in Cassandra**. No need to use SQL, CQL, or any database drivers to talk to the data layer. Just code and move on.

_ehem...for those of you familiar with Apache Cassandra, yes, I just said you could skip data modeling._

![Document API Flow](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/document-api.png?raw=true)

---

The `ASTRA` service is available at url [https://astra.datastax.com](https://dtsx.io/workshop). `ASTRA` is the simplest way to run Cassandra with zero operations at all - just push the button and get your cluster. `Astra` offers $25 credit/month and requires no credit card to setup.  That $25 gives you a lot of storage space and transactions, and you have no worries of being accidentally charged.

### 1. Register and Sign In to Astra

### ✅ Step 1a. Use the dialogs to create and account and/or sign in
You can use your `Github`, `Google` accounts or register with an `email`.

Make sure to chose a password with minimum 8 characters, containing upper and lowercase letters, at least one number and special character
- [Registration Page](https://dtsx.io/workshop)

![Registration Image](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/login-1000.png?raw=true)

- [Authentication Page](https://dtsx.io/workshop)

![Login Image](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/signin-raw.png?raw=true)

### 2. Configure and create your database
✅ 1. All of our databases are now serverless, so just click "Create Database" in the left pane and you're good to go.

✅ 2. **Choose your plan:** The "Pay as You Go" plan gives you $25/month of traffic and storage, and does not require a credit card - if you get close to the limit we'll let you know.  Click "Get Started."

✅ 2. **Name your Database:** With our new serverless plan you can have as many databases as you need.  For this workshop, use "ExploreStargate" as the database name and "Workshop" as the Keyspace name.
<img width="846" alt="image" src="https://user-images.githubusercontent.com/77410784/110698184-2e83b280-81a2-11eb-9906-506288876e5f.png">

✅ 2. **Select a cloud provider:** The free tier only allows GCP, other tiers will allow the other vendors.

✅ 3. **Select the region**: This is the region where your database will reside physically (choose one close to you or your users). For people in EMEA please use `europe-west1` idea here is to reduce latency.

✅ 4. **Click `Configure Database`**

_Note: The cloud provider `GCP` is chosen by default when using the **FREE** tier. Paid tiers allow provider choice._

![pic](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/astra-choose-a-plan-annotated.png?raw=true)

_Note: We've given you all of the values you need with each instruction. While Astra allows you to fill in these fields with values of your own choosing, **please follow our reccomendations to make the rest of the exercises easier to follow. If you don't, you are on your own! :)**_

✅ 5. **Fill in the database name** - `battlestax_db`.

✅ 6. **Fill in the keyspace name** - `battlestax`. It's really important that you use the name battlestax here in order for all the exercises to work well. We realize you want to be creative, but please just roll with this one today.

✅ 7. **Fill in the Database User name** - `battle_user`. Note the user name is case-sensitive. Please use the case we suggest here.

✅ 8. **Fill in the password** - `battle_password1`. Fill in both the password and the confirmation fields. Note that the password is also case-sensitive. Please use the case we suggest here.

✅ 9. **Create the database**. Review all the fields to make sure they are as shown, and click the **`Create Database`** button.

![my-pic](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/astra-create-and-configure-annotated.png?raw=true)

### 3. Activate Cassandra awesome
Honestly, there's not much to do here, but wait a couple minutes for your Astra database to start up. Once completed, you will have a fully managed Apache Cassandra database ready to rock and power your app.

You will see your new database `Pending` in the Dashboard.
![my-pic](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/astra-dashboard-pending.png?raw=true)

The status will change to `Active` when the database is ready, this will only take 2-3 minutes and you will also receive an email when it is ready.

![my-pic](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/astra-dashboard-active.png?raw=true)

#### Awesome! While you are waiting for your database to startup feel free to move to the next section.

<p align="center">
<a href="../../battlestax/wiki/CONCEPT2_What-can-Netlify-do-for-you">
 <img src="https://dabuttonfactory.com/button.png?t=NEXT+-+Move+to+Netlify&f=Roboto-Bold&ts=26&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>