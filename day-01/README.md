# Day 1 | Fundamentals of DevOps

Hello and welcome back to my channel.

Today is day one of the DevOps Zero to Hero course, and we will start with the basics.

What we are going to learn today is what DevOps is, why DevOps has come into the picture, and how to introduce yourself for a DevOps engineer position, whether you are a fresher or experienced.

We will also see some important questions that are usually asked in DevOps interviews.

People might ask you:

What are your day-to-day activities as a DevOps engineer?

Can you walk us through your day as a DevOps engineer?

What do you usually do every day?

These are important questions to know before you start learning DevOps tools or learn how DevOps fits into a software development lifecycle.

These are also questions that usually come at the beginning of an interview, so always be confident and prepared with your answers.

So let's start one by one.

First, what is DevOps?

If you look at textbook definitions of DevOps, there are hundreds of definitions.

Amazon has a definition for DevOps. Red Hat has a different definition.

But in general, what is DevOps?

If you ask me, DevOps is basically a culture.

DevOps is a practice or a culture that you adopt in your organization.

In general, you can say DevOps is a culture that you follow to increase your organization's ability to deliver applications.

That is the end goal of DevOps.

If you have to put it in one single line, you can say:

**DevOps is a culture that improves an organization's ability to deliver applications.**

At the end of the day, what any organization does is deliver its applications.

That delivery is the key factor.

Whether it is example.com, Amazon.com, or Flipkart.com, what is the end goal of any organization?

The end goal is delivery.

Let's say there is an organization called example.com.

Let's say example.com is taking 10 days to deliver a new version of an application, from V1 to V2.

Or let's consider PUBG.

PUBG is one of the widely played games.

Let's say there is an issue in PUBG, or they want to introduce a new feature in a new version.

If they are taking 10 days to introduce this version, everything else is done. Development is done, and everything else is complete from the development point of view.

But if they have to hold their application for 10 days just to deliver it through testing, staging, and finally production, that's not a good practice.

Ideally, whenever there is a security issue or a bug in your software, you should be able to quickly launch a new version.

For example, you are using an Android mobile and suddenly there is a bug that allows a hacker to get into your mobile phone.

What would Android do?

They would quickly launch a new version and ask everybody to upgrade to that version.

If you have enabled auto-upgrade, your Android would be upgraded automatically.

This process should take hours if possible. If it happens within one or two days, that is also good.

Instead of taking 10 days, if you can deliver your new version in one or two days, a couple of hours, or even minutes, that is DevOps.

DevOps is a process of increasing your ability to deliver applications.

But is it only about delivery?

No.

Most of the time, people compare DevOps with CI/CD.

If you are new to DevOps and don't know what CI/CD is, that's totally fine.

People often look at DevOps as CI/CD, which means Continuous Integration and Continuous Delivery.

But DevOps is about more than delivery.

We talked about improving delivery.

But how can you improve delivery?

Let's forget DevOps for a moment.

Let's say there is a company manufacturing chips, or a company manufacturing biscuits.

If they want to improve their delivery, what do they have to do?

They have to include automation.

DevOps is also about automation.

Let's say they have automated the process.

The chips are now being manufactured in one single day.

They reduced manual labor and brought in new machinery that can produce the chips in one day.

But is that enough?

Is it perfect for the customers?

No.

Customers would also look at the quality.

If you are manufacturing chips in one day, that's fine.

But as an end user, I would also look at the quality.

As a manufacturer, you would be looking at automation.

As a customer, you would be looking at quality.

DevOps is also about monitoring.

What is monitoring?

Let's take the same example.

You are providing the chips, you have automated the process, and you have maintained the quality.

But how would you ensure that the quality is maintained?

You have to build monitoring.

Whenever there is an issue with the quality or an issue with automation, somebody has to report it back to you.

That is monitoring.

Finally, there is one more important aspect.

You have quality.

You have automation.

You have monitoring.

The other important aspect is testing.

Testing is also one of the important aspects.

Without testing, you cannot ensure quality or ensure that your automation is working correctly.

Now let's take the definition again.

Previously, we called DevOps a process of continuously delivering in a quick manner.

But after understanding all of these things, we can say:

**DevOps is a process of improving delivery by making delivery quicker while ensuring proper automation, quality, monitoring, and continuous testing.**

This is the definition of DevOps.

For anybody who is just starting to understand DevOps, I would say:

**DevOps is a process of improving application delivery by ensuring that proper automation is in place, quality is maintained, continuous monitoring is in place, and continuous testing is performed.**

Monitoring is a very important aspect.

People also call it observability.

Monitoring and observability are closely related. Whenever we talk about monitoring, we will also talk about observability.

And finally, there is continuous testing.

This is DevOps.

This is a good definition of DevOps.

If somebody asks me in an interview, "What is DevOps?"

I would say:

"DevOps is a process of improving application delivery by ensuring proper automation, maintaining code or application quality, and ensuring continuous monitoring and continuous testing."

Now, what will you achieve with all of these things?

At the end of the day, your goal as a DevOps engineer should be to reduce manual processes during application delivery.

You have to speed up the process.

Let's say your application is being delivered and you are hired as a DevOps engineer.

Example.com is hiring a DevOps engineer.

What would the CEO or team manager expect from you?

If their application takes two weeks to deliver, the expectation from a DevOps engineer would be to reduce those two weeks to one week, while ensuring that all of these things are in place.

This is the basic definition.

I don't want to complicate the definition by including terms like cloud-native or other concepts that we will learn later.

As we progress, we will talk about cloud-native, serverless, shift left, and other concepts.

But for today, just understand these things.

That is more than enough for a beginner.

Now this is about what DevOps is.

If you understand what DevOps is and how to answer it in an interview, the next important thing is to understand **why DevOps**.

If your interviewer is looking to hire a good candidate, they may ask:

**Why DevOps?**

Why should I hire you?

Why should I hire a DevOps engineer?

Let's try to understand this in a very simple way.

Let's assume there is a developer.

The developer is writing code for an application.

Once the developer writes the code, what is the end goal?

It can be an application, a static website, or a web application.

The end goal for the company is the customer.

There has to be a customer who uses the application.

So the developer writes the code and the customer receives the application.

But what happens in between?

Let's go back around 10 years, when DevOps engineers and the DevOps process were not there.

Once the developer wrote the code, he had to check in the application code somewhere.

There would not be only one developer.

There would be multiple developers, so they needed a place to share their code.

They would put the code in a central location.

After that, there was no DevOps engineer.

There was someone called a system administrator, or a build and release engineer.

The system administrator would create a server.

The application created by the developer would then be deployed on that server.

The next process would involve somebody called a tester.

The tester would test the application on the server created by the system administrator.

Then there was another position called a build and release engineer.

Once the tester tested the application on the server, the build and release engineer would promote the application to the next level.

That level could be production, or it could be pre-production, which is also called a staging environment.

Once the application was tested properly in pre-production, the build and release engineer would move it forward to the customer on the production server.

These were the different processes that were involved.

Let me simplify the different terms.

One is the **system administrator**.

Another is the **build and release engineer**.

There were also people called **server administrators**.

Before DevOps, for one simple process, the end goal was to deliver an application from the developer's laptop to the customer.

There were different roles involved.

The system administrator was responsible for creating the server.

Why was a server required?

Because you cannot simply test an application on your personal laptop.

In an organization, you might say, "My application is working perfectly on my laptop."

Nobody is going to trust that.

At the end of the day, you have to test it on a server.

The system administrator would create the server.

It could be any platform.

Before cloud platforms like AWS became common, people used platforms such as VMware or OpenStack.

They also used other hypervisors, such as Xen, to create servers on their bare-metal infrastructure.

So the system administrator created a server.

Then somebody had to install the application on that server.

The developer created the application locally and checked the code into SVN, CVS, or another version-control system.

This was a centralized code repository because everybody needed access to the code.

The developer pushed the code to the repository.

Then the build and release engineer came into the picture.

What did he do?

He deployed the application onto the server.

To deploy the application onto the server, there had to be an application server on that server.

The application server is what holds the application on the server.

The server administrator used to create this application server.

So because multiple people were involved, there were different roles.

In a real-world scenario, there were other roles as well.

But even if we take these three roles, delivering an application from a developer's laptop to a production server involved:

- system administrators
- build and release engineers
- server administrators

The entire process could take, for example, 10 days.

The world of DevOps emerged and evolved because of this reason.

Multiple people were involved, and all of these activities required manual effort.

Whenever there is manual effort, the process becomes slow.

So, to automate this entire process, the world of DevOps emerged.

System administrators, build and release engineers, and server administrators were working closely together to deliver an application from the developer's laptop to production, which is ultimately used by the customer.

Because everything was manual and different teams were collaborating, the process took more time.

For example, it could take 10 days, one month, two months, or five days.

The entire communication and system were not effective.

So to improve this process, everyone moved toward a new concept called DevOps.

Why did DevOps evolve?

DevOps evolved to **improve the process of delivery**.

That is what we discussed earlier.

DevOps is a culture.

Why is it a culture?

Previously, there were multiple teams.

Now, instead of working as completely separate teams, DevOps brings people together around a common way of working.

As a DevOps engineer, tomorrow there might be a new tool that improves your efficiency.

You have to adapt to it.

You might have to change your process if that improves efficiency.

For example, your CTO might say:

"We are using this tool, but if you introduce another tool, our efficiency will improve."

As a DevOps engineer, you need to have the mindset to adapt to the new tool.

That is why DevOps is a culture that you build in your organization.

DevOps is a culture that improves the delivery process by adopting automation, ensuring quality in the application, continuously monitoring the system, and continuously testing the application.

By involving all of these things, you improve the efficiency of your organization.

That is the role of a DevOps engineer.

Now you understand what DevOps is and why DevOps is needed.

The next thing is how to introduce yourself as a DevOps engineer.

I have seen many people fail here.

When I ask people, "Tell me about yourself," or "What are your day-to-day activities?" people sometimes do not explain everything.

Sometimes people think they should explain themselves in only one or two minutes.

There is nothing like that.

If you have something unique or feel that you need more time, you can take your time.

If you want to explain what you are doing or what you do on a day-to-day basis, that's fine.

To introduce yourself, you can simply say:

"I am working as a DevOps engineer."

Then explain how many years of experience you have.

For example:

"I am a DevOps engineer. I have overall five to six years of experience and four to five years of experience in DevOps."

Before that, you might have been working as a system administrator, a build and release engineer, or a server administrator.

It is up to you.

You might also be coming from another background.

You might be a Java developer, Python developer, or automation engineer.

You can mention that as well.

Always try to include your previous experience.

If you are a fresher, you don't have to worry about these things.

You can simply say:

"I just started working as a DevOps engineer. I was passionate about learning DevOps."

But if you are an experienced software engineer or have previous experience, always mention your current DevOps experience and what you were doing previously.

That is important because the interviewer needs to understand the background you are coming from.

For example, if you are a system administrator switching your career to DevOps, an interviewer can understand that you already have experience with servers and server administration.

If the organization is using AWS, your previous experience may be useful for administering AWS servers, automation, or migrating existing physical infrastructure to cloud infrastructure.

So whenever you explain your experience, if you have experience in something before DevOps, mention it.

And don't lie by saying that you have 10 years of DevOps experience when that is not true.

Nobody is going to believe that.

Once you explain your current experience and your previous background, explain your roles and responsibilities.

For example:

"In my current organization, I take care of automation."

"I ensure that quality is maintained for the applications."

"I ensure that continuous monitoring is set up."

"And I have automated the testing process into the DevOps lifecycle."

This is how you can introduce yourself.

If the interviewer asks about tools and technologies, you can also explain them.

For example, you can say that you are using GitHub Actions for CI/CD, Kubernetes for deployment and container orchestration, Ansible for configuration management, or Terraform for infrastructure automation.

You can explain the tools you actually work with.

But for a beginner, you don't need to complicate your introduction with all of these tools.

For today, you can simply explain:

- your current experience in DevOps
- the background you are coming from
- your roles and responsibilities
- automation
- quality
- monitoring
- testing

These are the four important pillars we discussed:

**Automation, Quality, Monitoring, and Testing.**

That is how you can introduce yourself for a DevOps job role.
