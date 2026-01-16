# Unprecedented Technology Explosion
In 2022, ChatGPT exploded on the technology landscape and kicked off no less than a massive shift in enterprise and research focus and realigned the financial numbers on a worldwide scale. 

ChatGPT's phenomenal uptake was the first sign of a seismic shift. It took a mere two months to reach 100 million monthly active users, compared to TikTok's 9 months, Instagram's 30 months, and more than 3 years for Meta (Facebook). Granted that they leverage existing social media platforms to spread the news in ways not available before, but there is no denying that millions of users seem to have found something that excites and motivates them, and this is still happening. Overnight, a regular user with little to no training gained the power to write professional emails, marketing messages, summarize massive meeting transcripts succinctly in no time, complete homework assignments with a few clicks on the keyboard, polish a resume into something truly impressive, and so much more. 

In the few years since, Generative AI (the underlying technology for ChatGPT) has become the darling of cutting-edge technology, effortlessly pushing cloud/hybrid computing, security/compliance, data mesh/fabric aside, and even managing to surge ahead of quantum computing to become **the** talked-about technology.

All of a sudden, millions and billions of dollars are pouring into companies that create foundation models (the engine of Gen AI). Companies like OpenAI, IBM, Meta, Microsoft, and new ones like Anthropic and Mistral AI (with new ones appearing all the time) are rapidly creating and pushing their models to the markets. Vendors went into high gear to provide "Gen AI Platforms", "Gen AI SDK/Toolkits", "Gen AI protocols" in a frenzy. On the other hand, companies like NVIDIA shot up the chat on market cap because of the massive and global demand for GPUs to build and run Gen AI applications. Everyone is talking about Gen AI. It's no longer the next best thing after sliced bread; it's not even a cure for cancer, as Elon Musk recently declared - it's the singularity event. Skynet (pardon the reference to Terminator) is becoming self-aware. 

But is this just hype (on an unprecedented scale) for something that's now blown to such proportions and is _too big to fail_? Or is this truly a new revolutionary watershed moment in human history?
# Look at some evidence
Let's look at some data and what the industry is doing.
## Super rapid change in focus
One strange phenomenon with Gen AI development is how quickly the focus is changing. In the beginning, everyone talked about prompt engineering, how it is the "next big thing" in tech careers. See [this 2023 article](https://vault.com/blogs/innovate-with-influence-global-high-tech/prompt-engineering-the-next-big-thing-in-ai) for example. It even predicted a salary range of 60 to 375K! In less than 2 years, [Fortune](https://fortune.com/2025/05/07/prompt-engineering-200k-six-figure-role-now-obsolete-thanks-to-ai/) is already declaring it to be obsolete.

Next, we have prompt tuning and fine-tuning. Recognizing that LLMs rarely work well out of the box, vendors introduced tuning as a solution. If a model does not work, why just tune it with your data? However, fine-tuning an LLM is simply impractical because of the amount of data and brute computing power required. No business wants to do this because you are not guaranteed to get a better result with one or a few tunings. The cost is simply inhibitive. Prompt tuning is a light-weight tuning. It was promising but not robust enough and was soon discarded in favor of something like Low-Rand Adaptation (LoRA) tuning. Other tuning methods are appearing, so do not be surprised if by the end of 2026, no one talks about LoRA anymore.

Then there is the size of models. In the beginning, bigger is better. OpenAI's GPT models went quickly from hundreds of billions of parameters to trillions of parameters. Early vendors boast about how big they are, implying that they can handle more variety and more complex input. However, it became clear that it's great for casual users running the free version, but for enterprises paying for it, large models are expensive, impossible to train/tune, and simply do not scale to support a business properly. Now vendors are beginning to tout their Small Language Models (SLMs) and how these are "domain-specific" and are cheaper, easier to tune, and scalable. This is a nice "summary," but the details are often vague:
* Larger models do perform better (i.e., more use cases, better able to provide good output) - how can a business decide between cost and performance?
* How small is small? 10B parameters? Tens of billions? Or what? How can a business decide what size is big enough to deliver a good response but small enough to be affordable?
* What exactly are domain-specific models? Can a model trained by a third party really be "domain-specific" enough for a business?

The focus also moved from letting customers interact with models to providing wrapper capabilities. First, there were lots of chatbots, then we had AI Assistants, and in less than a year, the rage is now AI agents. Everyone is talking about AI agents, how they can solve all your business problems by automating everything. Salesforce, Microsoft, IBM, everyone is jumping on the AI agents bandwagon. From platforms for agent creation to orchestration, from low code to no code, you can get a simple to very complex PowerPoint showing you how AI agents will be the end of all your headaches and how they can help a business take off. 

Can Gen AI (and the current poster child in AI agents) really be that powerful? The answer is yes (if you talk to CEOs and other vendor execs driving the movement) or not really (if you talk to developers and actual implementors). The proper answer is probably not yet, and not quite.

Here are some important issues that no one wants to mention

## You can't cook a 15 lb turkey in an hour
Technology takes time to mature; a massive leap typically builds on many smaller innovations and years of lessons learned. One of the lessons is indeed recognizing outdated technology and moving on to something more promising. However, in Gen AI, innovations are rarely afforded the time to mature before being discarded. It often has the feel of a research pet project rather than a serious development project. Sometimes it is reflected in a lack of Quality Assurance effort (translation - not tested enough before it's pushed out), other times, features, capabilities, and interfaces do not reflect user requirements. They don't have time to be corrected or fleshed out before giving way to another tool/platform - and the same mistakes are repeated. 

It is even harder for customers, who often take years to implement and roll out changes, not to mention it takes months to convince them via discussions and proof of concepts. In Gen AI, a customer might finally buy into the technology and is training and planning to roll it out when they are told it's obsolete. It begs the question - why not just wait, period?

## Who is implementing it?
Let's look at some numbers.
* In this [Gartner 2025 Report](https://www.gartner.com/en/documents/6587902), on average, only 41% of gen AI product reaches production. If you have access to Gartner research, you can find more information, and this 41% are likely not business-critical use cases.
* In [another article](https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025), Gartner also predicted that 30% of Gen AI projects will be abandoned afte Proof of Concept by the end of 2025.

It is also beyond Gartner and numbers. See [this article](https://garymarcus.substack.com/p/generative-ais-crippling-and-widespread) that highlights some fundmental issue with how LLMs were designed and that they are not yet close to cracking open-ended, complex real life issues.

## Human circumstances are just fluid and complex
The thing is, we are talking about replacing very complex systems that often need a human touch. Say you are filing an insurance claim under special circumstances. It is likely not described in all the multi-inch binders of claims menus. Now, how does an agent figure it out? It has no information to go on (as in a RAG case), and its internal knowledge is likely devoid of anything useful. The best outcome is probably telling the user to wait on the phone for a real person (who needs to interpret the spirit of the guideline); any other answers it provides will likely be wrong or unacceptable. 

While most people would love to save time and let AI agents (or whatever comes next) handle their tasks quickly, I bet most people want to talk to someone to explain their situations if the mechanical voice tells you no, or something you don't understand, or just that your case is "outside of the guidelines".

# So - another unicorn or another tech mirage?
To be fair, Generative AI does represent an important watershed moment in how AI can be applied to make many human tasks faster, easier, and can scale to a much larger degree. It is very good for tasks such as:
* Generation (of text, images, based on input)
* Summarization
* Translation (human or programming languages)
* Summarization
* Extraction
* Coding tasks
* Chat

Just within this list alone, enterprises can find great value in reducing manual labor and speeding up processes. Procedures such as Retrieval-Augmented Generation (RAG) have greatly reduced hallucination, and there are sufficient advances to provide tooling and applications to support enterprise-grade use cases. 

However, customers should go into Generative AI with an open eye and not be too quick to buy into all the promises and hypes for solving your company's core, business-critical use cases with the level of robustness, accuracy, precision, and privacy compliance as what is already in place. Vendor CEOs and pundits are keen to point out all the WOW moments in presentations and flashy PowerPoints. Just keep in mind that until you can test it in your environment, under your conditions, these are not much more than a business dangling a potential carrot, which may or may not be a mirage done with a mocked-up environment. 