In addition to the user's system description, I believe that the data generator should receive more parameters.

## Model_config

Which LLM is the user interested in selecting? At present, I am exclusively utilizing OpenAI's model, which is available via an API. I'm uncertain about how to access LLMs such as PaLM-E or BLOOM.

Additionally, there may be a minor issue with the API for GPT-4. OpenAI has provided me with a preview API for 8000 tokens. To a great extent, I rely on ChatGPT Pro to utilize GPT-4. I'm unsure how to use GPT-4 in the same way as davinci (GPT-3).

Here is GPT-3:

```python
import openai
openai.api_key = "YOUR_API_KEY"

def generate_text(prompt):
    model_engine = "text-davinci-003"
    response = openai.Completion.create(
        engine=model_engine,
        prompt=prompt,
        max_tokens=1024,
        n=1,
        stop=None,
        temperature=0.5,
    )
    return response.choices[0].text.strip()

prompt = "Write a short story about a cat and a mouse."
response = generate_text(prompt)
print(response)
```

## system_description and few_shot_examples

I am unsure about the format of the **`system_description`**. From my understanding, after the **`Input Parser`** parses the user's prompt and a few examples, the **`Input Spec`** would pass the **`system_description`** and **`few_shot_examples`** to the **`Unlabeled Data Generator`**.

To confirm the format of the **`system_description`** and **`few_shot_examples`**, let's take the Movie Sentiment Classification Task IMDB (**[https://huggingface.co/datasets/imdb](https://huggingface.co/datasets/imdb)**) as an example. The **`system_description`** would be a **`string`** that serves as a meta prompt. For instance, it could provide instructions on how to complete the task or offer background information on the data. On the other hand, the **`few_shot_examples`** would be a small set of input-output pairs that illustrate the expected behavior of the system. In the context of the IMDB dataset, these examples could consist of a few movie reviews labeled as positive or negative.

```python
system_description = "I'd like to teach my children about movie sentiment classification. I plan to provide them with a set of comments and their associated sentiment, where 0 represents a negative sentiment and 1 represents a positive sentiment. By doing this, I hope to help my children develop their analytical and critical thinking skills while also introducing them to the fascinating world of natural language processing. Can you just give me a relevant example without give me the label?"

few_shot_examples = ["I would put this at the top of my list of films in the category of unwatchable trash! There are films that are bad, but the worst kind are the ones that are unwatchable but you are suppose to like them because they are supposed to be good for you! The sex sequences, so shocking in its day, couldn't even arouse a rabbit. The so called controversial politics is strictly high school sophomore amateur night Marxism. The film is self-consciously arty in the worst sense of the term. The photography is in a harsh grainy black and white. Some scenes are out of focus or taken from the wrong angle. Even the sound is bad! And some people call this art?<br /><br />. The sentiment result is 0.", 

"Its not the cast. A finer group of actors, you could not find. Its not the setting. The director is in love with New York City, and by the end of the film, so are we all! Woody Allen could not improve upon what Bogdonovich has done here. If you are going to fall in love, or find love, Manhattan is the place to go. No, the problem with the movie is the script. There is none. The actors fall in love at first sight, words are unnecessary. In the director's own experience in Hollywood that is what happens when they go to work on the set. It is reality to him, and his peers, but it is a fantasy to most of us in the real world. So, in the end, the movie is hollow, and shallow, and message-less. The sentiment result is 0.",

"If the crew behind \"Zombie Chronicles\" ever read this, here's some advice guys: <br /><br />1. In a \"Twist Ending\"-type movie, it's not a good idea to insert close-ups of EVERY DEATH IN THE MOVIE in the opening credits. That tends to spoil the twists, y'know...? <br /><br />2. I know you produced this on a shoestring and - to be fair - you worked miracles with your budget but please, hire people who can actually act. Or at least, walk, talk and gesture at the same time. Joe Haggerty, I'm looking at you...<br /><br />3. If you're going to set a part of your movie in the past, only do this if you have the props and costumes of the time.<br /><br />4. Twist endings are supposed to be a surprise. Sure, we don't want twists that make no sense, but signposting the \"reveal\" as soon as you introduce a character? That's not a great idea.<br /><br />Kudos to the guys for trying, but in all honesty, I'd rather they hadn't...<br /><br />Only for zombie completists. The sentiment result is 0."]

# Note that the red line is handcrafted by myself
```

And I will use this `prompt` as the input to the API:

```python
prompt = system_description
if few_shot_examples is not None:
    for each in few_shot_examples:
        prompt +=  "\n" + each
```

```python
prompt = 'I\'d like to teach my children about movie sentiment classification. I plan to provide them with a set of comments and their associated sentiment, where 0 represents a negative sentiment and 1 represents a positive sentiment. By doing this, I hope to help my children develop their analytical and critical thinking skills while also introducing them to the fascinating world of natural language processing. Can you give me a relevant example without give me the result?\nI would put this at the top of my list of films in the category of unwatchable trash! There are films that are bad, but the worst kind are the ones that are unwatchable but you are suppose to like them because they are supposed to be good for you! The sex sequences, so shocking in its day, couldn\'t even arouse a rabbit. The so called controversial politics is strictly high school sophomore amateur night Marxism. The film is self-consciously arty in the worst sense of the term. The photography is in a harsh grainy black and white. Some scenes are out of focus or taken from the wrong angle. Even the sound is bad! And some people call this art?<br /><br />. The sentiment result is 0.\nIts not the cast. A finer group of actors, you could not find. Its not the setting. The director is in love with New York City, and by the end of the film, so are we all! Woody Allen could not improve upon what Bogdonovich has done here. If you are going to fall in love, or find love, Manhattan is the place to go. No, the problem with the movie is the script. There is none. The actors fall in love at first sight, words are unnecessary. In the director\'s own experience in Hollywood that is what happens when they go to work on the set. It is reality to him, and his peers, but it is a fantasy to most of us in the real world. So, in the end, the movie is hollow, and shallow, and message-less. The sentiment result is 0.\nIf the crew behind "Zombie Chronicles" ever read this, here\'s some advice guys: <br /><br />1. In a "Twist Ending"-type movie, it\'s not a good idea to insert close-ups of EVERY DEATH IN THE MOVIE in the opening credits. That tends to spoil the twists, y\'know...? <br /><br />2. I know you produced this on a shoestring and - to be fair - you worked miracles with your budget but please, hire people who can actually act. Or at least, walk, talk and gesture at the same time. Joe Haggerty, I\'m looking at you...<br /><br />3. If you\'re going to set a part of your movie in the past, only do this if you have the props and costumes of the time.<br /><br />4. Twist endings are supposed to be a surprise. Sure, we don\'t want twists that make no sense, but signposting the "reveal" as soon as you introduce a character? That\'s not a great idea.<br /><br />Kudos to the guys for trying, but in all honesty, I\'d rather they hadn\'t...<br /><br />Only for zombie completists. The sentiment result is 0.'
```

I pass it to ChatGPT-3.5:

```python
Sure, here's an example comment without the label:

"The cinematography in this film is absolutely breathtaking. Each shot is like a work of art, and the way the camera captures the scenery is truly remarkable. The soundtrack is also amazing, perfectly complementing the visuals to create an immersive experience. However, the pacing of the film could have been better. Some scenes drag on for too long, and it feels like the story loses momentum at times."
```