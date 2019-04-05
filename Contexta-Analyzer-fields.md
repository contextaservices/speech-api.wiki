# Contexta Analyzer Fields


Contexta Analyzer analyzes transcriptions of business phone calls and provides a list of additional (meta) field in each transcription that give more insight into the content of the conversation as well as some performance benchmarks for the speaker. The metrics are placed on three different levels:

1. Full conversation metrics
1. Speaker metrics
1. Segment metrics


## Full conversation metrics

### metadata.keywords


example:

[
      "online energie vergelijker",
      "vorig jaar",
      "variabel tarief",
      "energiecontract vullen",
      "bepalen hoeveel",
      "oxxio loopt",
]


### metadata.total_duration
Total duration in seconds. 

example: 65.55

### metadata.total_silence

Total duration of silences in this file in seconds

example: 34.32



### metadata.silence_ratio
The share of silences in the audio file. This is the total silence duration divided by the total audio duration.

type: float
example: 0.18

### metadata.word_count
Total number of words.

type: integer
example: 382


### metadata.talk_speed
The average number of words per second.

type: float
example: 3.27
    
### metadata.num_speakers

### sentiment_score


### sentiment_pos_count


### sentiment_neg_count


    "num_speakers": 2,
   "sentiment_score" : "positive",
   “sentiment_pos_count” : 3,
"sentiment_neg_count" : 48
  }
 


Speaker metrics

        "total_duration": 22.95,
        "word_count": 77,
        "talk_speed": 3.35,
        "talk_ratio": 0.46


## Segment metrics


### question 

“True” / “False”. 


### metadata.sentiment 

“positive”  / “negative”


