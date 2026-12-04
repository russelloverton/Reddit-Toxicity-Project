# 2026 Spring Language in Social Media Project
This is the project my group and I did for my junior year linguistics/cs course that was about social media.
We were curious whether people who participate in 'toxic' subreddits were more likely to be toxic in unrelated subreddits. 

This repo contains the python script used to classify every comment, along with our research poster and final paper. Below is a brief
explanation of the project. First, I want to go over details on the script, though.

## The Script
socialmediaproject.py is the script that we ran in Google Colab to download all the Reddit comments form ConvoKit, run them through toxic-bert, 
and then save them to my Google Drive (and eventually duckdb on my server). It's specifically set up for an A100 GPU, though it can easily
be altered to be able to run on other GPUs such as an H100. For reference, it took 2-3 days on an A100 with high ram turned on.

Things to be aware of:
  - If you run this on Colab, you have to keep your computer on the whole time. If you close your computer or turn it off, Colab will stop everything. To remedy this, the script saves the work as it goes and won't rescore the same subreddit. Because of Colab not letting me close my laptop, I had to walk around campus for 2 or so days with an open laptop so it would continue running. I don't recommend that.
  - I fixed a number of bugs that made Colab crash, especially ones that ran into ram limits. However, I haven't tested it with subreddits other than the ones we used, or with other classifiers. It's likely that it would not be able to handle large classifiers or decision models. I had to restart this around 15 times because it kept running into new issues as it got further along the corpus.
  - The size of the files is large (≈40 GB), so you'll need to have plenty of space in your Google Drive if this is run on Colab.
  - ConvoKit is incredibly slow to download, so be prepared for that to take a day or so. 

## Introduction 
Reddit hosts over 100k communities, known as subreddits, and users often participate in multiple subreddits with different topics. 
Subreddits very significantly in terms of their toxicity, hate, and tolerance. However, it is unknown if users of certain toxic 
subreddits were more likely to transfer that toxicity over to unrelated mainstream subreddits. Therefore, we tested this using a BERT
classifier and a large corpus of Reddit comments.

## Methods
We first created a list of subreddits we felt were 'toxic.' This is fully subjective, but we tried to rely on outside sources such as Wikipedia and articles to avoid
too much of our own biases. We then made a list of large subreddits that were not controversial/toxic. We hoped to find users who had commented on at least one toxic 
subreddit and at least one 'mainstream' subreddit, then see how toxic they were on each subreddit and determine if they were more toxic on mainstream subreddits than 
users who did not use toxic subreddits. 

After the lists, we downloaded ≈222.7M Reddit comments from ConvoKit, an archive/dataset of Reddit comments up until October 2018. We then ran them all through [unitary/toxic-bert](https://huggingface.co/unitary/toxic-bert), 
a classifier based on BERT that was fine-tuned to label text as toxic, severely toxic, obscene, a threat, an insult, an identity attack, sexually explicit, or none of these. 
Then, after running each comment through the classifier, we looked specifically at the % toxic that toxic-bert labeled each comment. Specifically, we compared the toxicity
in comments from mainstream subreddits from users who did not use any of the chosen toxic subreddits and from users who did.

From there, we calculated a number of measures, such as if a person is, on average, more toxic in mainstream subreddits for each additional toxic subreddit they comment in, 
the average toxicity in each subreddit (to check our own labels), and the mean toxicity from users of every subreddit in a separate, mainstream subreddit.

## Results

Users who participated in hate subreddits had a higher average
toxicity score in mainstream subreddits (0.148) compared to
users who only participated in mainstream subreddits (0.140),
with 17.4% of hate sub users' comments exceeding a toxicity
score of 0.4, compared to 14.3% of non-hate users.

Toxicity also increased with hate sub participation: mean
toxicity rose from 0.140 (no hate subs) to 0.145, 0.150, and
0.152 for one, two, and three or more hate subs respectively,
suggesting a dose-response relationship.

Users from r/GreatApes, r/Braincels, and r/fatpeoplehate
showed the highest mainstream toxicity (0.171, 0.161, 0.160).
Notably, hate sub participants were generally less toxic in
mainstream spaces relative to their in-sub behavior, while
mainstream sub users showed little change across subreddits.

## Discussion

The results from our analysis confirmed our hypothesis that
participants in toxic subreddits would tend to carry that
toxicity over to mainstream subreddits, although with a lesser
effect than we expected. We suspect that this is largely
explained by people feeling empowered to say their more
controversial opinions in subreddits where the other users
agree with them, whereas in mainstream subreddits, their
opinions are on the fringe and they risk facing moderation.
The fact that a small amount of toxicity is brought over by
users into the mainstream subreddits indicates some level of
persistence in this toxicity, whether it is an online persona or
related to the individual’s personality.

As for the change in toxicity, it makes sense that all the toxic
subreddits decrease in toxicity. This is likely due in part to
users moderating themselves due to social pressure or
moderation concerns.

Comparing the number of toxic subreddits a user participated
in, there was an association between mainstream subreddit
toxicity and the number of toxic subreddits the user
participated in. This can be attributed to a higher exposure to
toxic content, along with an indication of previously held
toxic beliefs
