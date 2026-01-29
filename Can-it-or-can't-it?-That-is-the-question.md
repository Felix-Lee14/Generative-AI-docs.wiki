One of the fun facts for Gen AI is that new terminologies are popping up so rapidly. If someone has the monopoly on coining acronyms for these things, you would get rich faster than all the YouTubers claiming how dangerously smart they have become by learning AI. 

One of the newer ones is the Large Reasoning Model (LRM); think of it as an LLM with "reasoning capabilities". But what does that really mean?

## What is "Reasoning" in an LRM?
In an LLM, it responds by calculating probabilities. When you provide an input or a query, the LLM simply calculates what the most likely next word(s) are. This is not reasoning, but rather a very well-informed "educated guess". 

This is especially an issue when dealing with math problems. 

I have worked with various reasoning models, and one of the characteristics is to output the reasoning steps for solving a problem. One typical problem I would try is to ask the model to find the roots of a 3rd degree polynomial, such as: X^3 - 3X^2 + X + 6 = 0. There are generally two approaches. 
1. The model reasons that the roots are in the form of (X - a)(X - b)(X - c) = 0. It then figures that the product of a, b, and c must give 6. Next, it identifies the candidates for a, b, and c as +/-1, +/-2, or +/-3. Next, it simply brute-forced and tried all six candidates to find the roots.
2.  Is similar to 1. The difference is that once it finds the first root, it factors it out from the original equation to get a quadratic equation. From then on, it uses the quadratic equation. 
### The Good
This demonstrates good reasoning capabilities. I mean, I have used both methods in my high school days. In such problems, LRMs do exhibit better behavior than some older LLMs. Although many current LLMs would now have reasoning built in, even though they do not explicitly call themselves LRMs.

### The Bad
The problem here is that this is just like a high school math problem. The roots are integers that factor perfectly into the number 6. In real life, nothing is ever that neat. The roots may not all be integers, and may not even be all real numbers.

When I tried to change the input (for example, change 6 to 7), you get some weird answers. The reasoning is still sound, but the models I used were looking for integers, and when that does not work, they made up some answers.

### The Ugly
One of the models I tried would factor out the first root and reduce the equation to a quadratic. It then applied the quadratic equation. Personally, I like the logic as this looks to be better able to handle non-integer roots. In some ways, it is (disclaimer - I did not try with complex roots). However, there is a problem. I ran the same equation more than one and I got different answers. This again shows that the model was not truly "answering". It might know how it can get the answer, but it does not mean it can perform it properly, or at least consistently.

In some way, this is worse. It is better to get an obviously wrong answer than to have a "possibly" wrong answer.

## Epilogue
While there are still kinks in reasoning models, they do represent a great step forward. It is performing human-like thinking to solve problems instead of just simple probability calculation. That said, it is still a long way from the reasoning capability of a trained person. 

Another caveat is that, a reasoning model often consumes tokens in reasoning. You can end up paying a lot more.
