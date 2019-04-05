# Contexta Analyzer Fields


Contexta Analyzer analyzes transcriptions of business phone calls and provides a list of additional (meta) field in each transcription that give more insight into the content of the conversation as well as some performance benchmarks for the speaker. The metrics are placed on three different levels:

1. Full conversation metrics
1. Speaker metrics
1. Segment metrics


## Full conversation metrics

Fields containing information about the full conversation.

### metadata.keywords
This field contains the most important keywords or phrases from the conversation.

* type: array

example:
{
[
      "online energie vergelijker",
      "vorig jaar",
      "variabel tarief",
      "energiecontract vullen",
      "bepalen hoeveel",
      "oxxio loopt",
]
}


### metadata.total_duration
Total duration in seconds. 

* type: float
* example: 65.55

### metadata.total_silence

Total duration of silences in this file in seconds

* type: float
* example: 34.32



### metadata.silence_ratio
The share of silences in the audio file. This is the total silence duration divided by the total audio duration.

* type: float
* example: 0.18

### metadata.word_count
Total number of words.

* type: integer
* example: 382


### metadata.talk_speed
The average number of words per second.

* type: float
* example: 3.27
    
### metadata.num_speakers

### sentiment_score


### sentiment_pos_count
The number of positive segments in this conversation.

* type: integer
* example: 3

### sentiment_neg_count
The number of negative segments in this conversation.

* type: integer
* example: 1


## Speaker metrics

These are speaker based performance metrics. These can be found in the **SpeakerList** section of the transcription for each individual speaker.

### metadata.total_duration
Total duration in seconds.

* type: float
* example: 22.95

### metadata.word_count
Total number of words spoken by this speaker.

* type: integer
* example: 77

### metadata.talk_speed
The talking speed of this speaker, measured in average number of words per second.

* type: float
* example: 3.35

### metadata.talk_ratio
The part of the conversation in which this speaker is talking. 

* type: float
* example: 0.46


## Segment metrics


### question 
A boolean setting that indicates whether the segment is a question, using a Contexta NLP model.

* type: string
* possible values: [“True” , “False”]


### metadata.sentiment 
Indicates what the sentiment of this segment was, using a Contexta NLP model.

* type: string
* possible values: [“positive”, "neutral", “negative”]


