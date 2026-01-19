# Meaning of LLM Size
In the early days, Generative AI's focus was on the size of an LLM. What does that mean? And does size really matter?

Instead of having a long discussion on the meaning of parameters (something like a GPT-4 or GPT-5 likely has trillions of these), let's just use an analogy.

## Size factor - how much it knows
Consider teaching children with as many resources as you want. You can use books, the internet, web pages, online courses, or in-person classes; take them to museums, to corporate offices as trainees; learn all the programming languages and all sorts of natural languages; teach them in arts, musical instruments, and even opera singing - you get the idea. Now, of course, this is going to take a long time (likewise, building and creating something like GPT models takes a lot of time).

So one of the factors in how **big** the LLM will be is how much you want it to know, the number of disciplines and branches of knowledge you want it to know.

## Quality of training material is vital
Suppose you haven't paid a lot of attention to where you got your training material. You might use outdated books (for example, programming languages are quickly outdated); Web pages may have content that is wrong or biased; statements in articles may be opinions and not facts. The LLM does not check on its own. Worse, there is no ethical, moral, or value judgment (I am speaking about the raw, base LLM, not the expensively tuned ones). If you feed it thousands of articles and always associate the word "overrated" with Gen AI, then the LLM simply sees that as a highly probable match. And when you ask anything about Gen AI, it will likely respond with "overrated". And if you read in a lot of articles or data that contains swear words, then your LLM will become foul-mouthed.

This is just garbage-in, garbage-out. This is much more of a problem in the early days when vendors are less discriminating about their training data source. Today, many filter out hate, abusive and profane (HAP) content. However, this is not sufficient. You still must have good data. For business, there must be no copyrighted data, or the LLM may output items that can cause you a business lawsuit.

## Reciting Hamlet in Swahili is nice....
The reason why LLM can be so big is that it can be trained with all sorts of data. It may have the entire catalogue of Shakesphere's collection, and it could have learned all sorts of languages. In a global setting, you might want to teach a Hamlet class in a different language. However, that is a very rare request that 99% of users would not need to perform. Having an LLM knowing all sorts of non-business knowledge is great for general consumption, but is wasted for business. It simply means it is much more expensive to run. Think about hiring a programmer for Python coding. You just need someone trained in Python, and that is sufficient. You can, of course, hire someone who is an SME in all sorts of programming languages - it just means that you will have to pay a much higher salary for skills you don't need. 

This is why huge LLMs are slowly falling out of favor. Initially, they need to be big because the variety of general users represents a huge range of requests and queries. The LLMs need to know a lot to create this "WOW" moment across the globe. But general users do not generate revenue - businesses do. Businesses, however, have found that most of the LLM knowledge is meaningless for them and is simply an extremely heavy overhead. This is what gives rise to SLMs and domain-specific models.

## Harder to teach someone with thirty PhDs than just one?
Imagine walking into a room and needing to teach two candidates something they know nothing about. Both of them are already SME in the topic, but do not know your specifics. The difference is that one person has thirty PhDs under the belt, and the other just the one (your topic). What do you think might happen?

The one-PhD person will only focus on the subject, ask relevant questions, and learn the specifics. 

The other? Probably end up asking and trying to digest the information in relation to all thirty fields. Some will be relevant, and others may be somewhat related, and still others have nothing to do with what you are teaching. The 30-PhD person will try to assimilate the new knowledge everywhere. However, all of that was for the benefit of the person, not your use case.

This is the same with LLM compared with SLM (I am using these terms in a relative sense). Training large models take a lot more time and resources than smaller models.

## Larger can be more creative
Another reason why large LLMs can be problematic is that they can be more creative or stubborn when the training data is not well-balanced. Again, keep in mind that LLMs are probability machines. The bigger the LLM, the more possible outcomes it is aware of, and so it can be more creative. This is why, when you are writing a story, a larger LLM is better (provided you don’t have to pay for it).

If an LLM was trained with millions of relevant, but different, entries on a topic, it has a large set of possible outcomes, and so its response may show many different answers if you repeatedly ask the same question. However, if the millions of entries are all similar, then you always get pretty much the same answer no matter how many times you ask, or even if you change how you ask. I have users saying they try to get some models (or apps) to rewrite something, but it just cannot (or will not). This again has something to do with the data, and also the wrapping applications.

## What about Domain-Specific models?
Beyond LLM and SLM, there is also the notion of a Domain-Specific model. Instead of focusing on size, it focuses more on a specific knowledge branch (domain) used to train the model. So, for example, models may be trained superficially to handle audio, image, legal matters, or finance tasks. Again, these are terms used to provide a concept. The problem is that just because you use a US or EMEA-built legal model, it does not mean it is good at handling AP cases. The bottom line is that you always have to look at what data was used to train the model, and how close they are to your specific use cases. 

So transparency is an important factor in selecting models. You want vendors who can tell you what went into the recipe when cooking the model.

## High-level rule of thumb
* LLM - typically can handle a lot of tasks fairly well as is. If you are doing something general or want to handle multiple use cases with a single model, and you do not require precision all the time, this can be a great fit. Otherwise, be wary about cost, especially if you need to tune.
* SLM - Be careful what’s considered “small” by a vendor, as there is no real definition. One person’s small can be another’s medium/large. SLM typically is easier and cheaper to tune, but you may need different SLM or tuning to address multiple use cases.
* Domain-Specific - these are good if you can find the right one, and generally may be even easier to tune to your specific use cases.
* **In All Cases** - you must test. By nature, Gen AI models are not predictable, and do not assume they have been tested for your use cases. Gen AI can be powerful, but only if you have the proper model with proper tweaking/tuning.


