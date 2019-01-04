Transcripts return by the /transcripts/:transcriptId have the following format:
```javascript
{
  "name": "02e0dd49e6dec6d360ef1718fe374ee7",     // file name (with no extension) 
  "overall_conf": "0.94",                         
  "path": "02e0dd49e6dec6d360ef1718fe374ee7.wav", // original file name (with extension)
  "word_count": "107",                            // total number of words in the conversation 
  "SpeakerList": [                                // An array of speakers found in the conversation
    {
      "spkid": "spk1"                             // speaker id referenced by the speech segments
    },
    {
      "spkid": "spk2"
    }
  ],
  "SegmentList": [                                // An array of speech segments (sentences).
    {
      "spkid": "spk1",                            // The speaker id for this speech segment.
      "question": "False",                        // This attribute is true if the speech segment is a question. ex: 
                                                  // When this attribute is True, the segment should be punctuated
                                                  // with a ?
      "words": [                                  // An array of words said in this speech segment
        {
          "text": "goedemorgen",                  // The text of the word.
          "conf": "1.00",                         // TODO
          "dur": "0.75",                          // duration of the word in seconds 
          "stime": "2.23"                         // start time of the word in seconds since the begining of the audio.
        },
        {
          "text": "inpakt",
          "conf": "0.50",
          "dur": "0.45",
          "stime": "3.10"
        },
        {
          "text": "energie",
          "conf": "0.77",
          "dur": "0.39",
          "stime": "3.55"
        },
        {
          "text": "service",
          "conf": "0.97",
          "dur": "0.51",
          "stime": "3.94"
        },
        {
          "text": "je",
          "conf": "1.00",
          "dur": "0.15",
          "stime": "4.57"
        },
        {
          "text": "spreekt",
          "conf": "1.00",
          "dur": "0.30",
          "stime": "4.72"
        },
        {
          "text": "met",
          "conf": "1.00",
          "dur": "0.15",
          "stime": "5.02"
        },
        {
          "text": "Henk",
          "conf": "1.00",
          "dur": "0.27",
          "stime": "5.17"
        }
      ]
    },
    {
      "spkid": "spk1",
      "question": "True",
      "words": [
        {
          "text": "goedemiddag",
          "conf": "0.97",
          "dur": "0.54",
          "stime": "7.24"
        },
        {
          "text": "waar",
          "conf": "1.00",
          "dur": "0.18",
          "stime": "7.84"
        },
        {
          "text": "kan",
          "conf": "1.00",
          "dur": "0.12",
          "stime": "8.02"
        },
        {
          "text": "ik",
          "conf": "1.00",
          "dur": "0.06",
          "stime": "8.14"
        },
        {
          "text": "u",
          "conf": "1.00",
          "dur": "0.09",
          "stime": "8.20"
        },
        {
          "text": "mee",
          "conf": "1.00",
          "dur": "0.12",
          "stime": "8.29"
        },
        {
          "text": "helpen",
          "conf": "1.00",
          "dur": "0.36",
          "stime": "8.41"
        }
      ]
  ]
}
```
