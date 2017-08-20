## Historical Sentiment

In 0.1 increments from -1 to 1:
* influencer_sentiment_day(d)
* influencer_sentiment_day(d-1)
* influencer_sentiment_day(d-2)
* influencer_sentiment_week(w-1)
* influencer_sentiment_week(w-2)
* influencer_sentiment_week(w-3)
* influencer_sentiment_week(w-4)
* influencer_sentiment_month(m-2)
* influencer_sentiment_30day_high
* influencer_sentiment_30day_low

## Historical stock price

All fields normalized to open_day(d), in increments of 0.005:
* open_day(d)-close_day(d-1)
* close_day(d-1)
* max_day(d-1)
* low_day(d-1)
* close_day(d-2)
* max_day(d-2)
* low_day(d-2)
* close_week(w-1)
* close_week(w-2)
* close_week(w-3)
* close_week(w-4)
* close_month(m-2)
* close_month(m-3)
* price_30_day_high
* price_30_day_low



