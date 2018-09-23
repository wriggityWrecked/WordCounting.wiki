# Motivation

Twitter is a widely used medium by a variety of sources, some of which can be interesting, amusing, or downright toxic. Professionally, I've used a Java library [Twitter4J](http://twitter4j.org/en/) to generate tweets autonomously from an embedded system (i.e. robot), but rather than generating content I wanted to examine data. Specifically, I wanted to characterize the platform used by interesting individuals (namely the current president of the United States) concerning patterns in content tweeted. After very briefly reading natural language processing articles I realized I needed to do the following:

1. Obtain relevant text to analyze (in this case tweets, but could originate from anywhere)
2. Process the text by removing unnecessary punctuation, stop words, and other extraneous formatting (e.g. HTML)
3. Count the words in a useful context, i.e., aside from total include positive and negative word counts
4. Plot the results in an easy to view format
5. Automatically publish / blog results at a certain time interval

Below I'll outline the process for (attempting) to solve each problem. 

# Outline

## Content (Text) to analyze

I've wrote some web-scrapers in the past, but wanted to use Twitter's free search API [link](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets.html) with the Python requests library. This was pretty easy to use, especially since the output text was utf-8 JSON. 

The authentication method used is token based, so after obtaining one for the 'app' [link](hts://apps.twitter.com/app/) in this can be used to generate a bearer token. Once the bearer token is in hand, it's used as part of the request. See the module::method tweet_requester::obtain_bearer_token for details, where the input is specified by Twitter [link](https://developer.twitter.com/en/docs/basics/authentication/overview/application-only#issuing-application-only-requests).

Once the bearer token is obtained, tweet data is requested with the following parameters:

1. Twitter Handle
2. Start Time
3. End Time

while also requesting for extended tweets (full tweet text) and specifying the count to the max allowed value. Also, retweets are requested to be excluded. After making a successful request, the tweets are stored in an ordered dictionary by unix timestamp (oldest to newest) mapped to the relevant tweet text. 

## Processing Text

After obtaining the text, it's now time to do something with it. First, whitespace is stripped and everything is converted to lowercase. Then, because tweeters use the HTML ampersand, that is stripped out before filtering any punctuation (a punctuation filter will strip out the ampersand, leaving 'amp' as a result). Finally, after filtering punctuation we now have something to count. 

Future work: 

1. Use [NLTK's](https://www.nltk.org/) tokenizer to process text
2. Before stripping data, use NLTK's sentiment analyzer to score a tweet

## Counting and Stats

It's tempting to write a for loop and count yourself, but in Python is seems there's always a handy library [(relevant xkcd)](https://xkcd.com/353/) to help : [collections.Counter](https://docs.python.org/2/library/collections.html#collections.Counter). Once a tweet's text is counted, the stop words are removed by simply deleting dictionary keys if they are present. Now we have something to analyze as far as word counting is concerned and the collection methods (addition, subtraction, etc) are handy for processing text incrementally so we can average between steps. 

In addition to counting words, positive and negative words are counted as well. 

Other stats generated are:

* average time between tweets
* average words per tweet (excluding stop words)
* percentage of positive words (of total words excluding stop words)
* percentage of negative words (of total words excluding stop words)

## Data Presentation

I've had some experience using [matplotlib](https://matplotlib.org/api/) (way back for my master's thesis and work projects) and found that you can really generate some beautiful looking plots. To display the counted words I elected to use a bar plot showing the top words, top positive words, and top negative words. 

# Simple Example

## Data from Twitter handle 'github'

Python structure (raw unprocessed as from Twitter):

```
OrderedDict([(1527606040, 'The new Privacy Statement and Terms of Service are in effect. Thank you to everyone who sent us feedback in our Site Policy repository. https://t.co/P4jSoe3KNT'), (1527613017, "Enter our Community Forum challenge by sharing what you've learned with GitHub Learning Lab! https://t.co/FRurZqq4JH"), (1527692621, "The UN's free expression expert @davidakaye's report on content moderation and #FREEDEX is out! Read about the report and our contribution to it. https://t.co/Quq5GSjQ0z"), (1527707704, "Need a Swiss Army knife for penetration testing, debugging, and testing web traffic that's free and open source? @mitmproxy may be just what you're looking for. https://t.co/ds8X1K5hjx https://t.co/RFlNTOTPJQ"), (1527781503, "There's just one day left to submit a proposal to speak at this year's Universe. We can't wait to see you on stage! https://t.co/m8gFPWjvYf https://t.co/RvZY9U1o1K")])
```

JSON pretty print (raw unprocessed as from Twitter)

```
{
  "1527707704": "Need a Swiss Army knife for penetration testing, debugging, and testing web traffic that's free and open source? @mitmproxy may be just what you're looking for. https:\/\/t.co\/ds8X1K5hjx https:\/\/t.co\/RFlNTOTPJQ",
  "1527613017": "Enter our Community Forum challenge by sharing what you've learned with GitHub Learning Lab! https:\/\/t.co\/FRurZqq4JH",
  "1527692621": "The UN's free expression expert @davidakaye's report on content moderation and #FREEDEX is out! Read about the report and our contribution to it. https:\/\/t.co\/Quq5GSjQ0z",
  "1527606040": "The new Privacy Statement and Terms of Service are in effect. Thank you to everyone who sent us feedback in our Site Policy repository. https:\/\/t.co\/P4jSoe3KNT",
  "1527781503": "There's just one day left to submit a proposal to speak at this year's Universe. We can't wait to see you on stage! https:\/\/t.co\/m8gFPWjvYf https:\/\/t.co\/RvZY9U1o1K"
}
```

TODO processed data


## Plot of Data with Stats

    Number of tweets: 5
    Average Time Between Tweets: 9:44:52
    Average words per tweet: 14.0
    % of positive words: 5.7
    % of negative words: 1.4

![github example](https://github.com/wriggityWrecked/WordCounting/blob/master/github_wiki_example.png)


# Things Learned

## PyCharm

For python I was pretty happy with VIM and Sublime, but after using PyCharm I don't want to go back. This was helpful when starting the project: [link](https://www.jetbrains.com/help/pycharm/project.html)

Modularize often and early: too frequently I am undisciplined in my side projects to modularize code. Though I blame the drive to prove an idea works in an non-optimal sense, structure and modularity should be the main driver and laziness is a poor excuse.