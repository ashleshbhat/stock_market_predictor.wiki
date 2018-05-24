# New York Times Developer API

## Article Search
With the Article Search API, you can search New York Times articles from Sept. 18, 1851 to today, retrieving headlines, abstracts, lead paragraphs, links to associated multimedia and other articles.

[Access NTY Developer ](https://developer.nytimes.com)


## Function used to get New York Times news data 

This function Makes the API call with the keywords with **keywords**,**begin date** and **end date** passed to it. 
Note that the querry is made only under the Technology section.
It extracts only 3 data feilds from the json which are **snippet** , **abstract** and **lead_paragraph**

```

def get_NYT_data(querry,begin_date,end_date):
    url = ('https://api.nytimes.com/svc/search/v2/articlesearch.json?'
    '&api-key=3db8810edc4847fb895660fffe514214'
    '&q='+querry+
    'fq=Technology'
    '&begin_date='+begin_date+
    '&end_date='+end_date+
    '&fl=snippet,abstract,lead_paragraph'
    )
    #print(url)
    response = requests.get(url)
    data = (response.json())
    
    response = data['response']
    docs = response['docs']

    #print(response)
    output = ""
    news_count= 0
    for news in docs:
        if 'snippet' in news:
            snippet = news['snippet']
            output = output + snippet
            
        if 'abstract' in news:
            abstract = news['abstract']
            output = output + abstract
            
        if 'lead_paragraph' in news:    
            lead_paragraph = news['lead_paragraph']
            output = output + lead_paragraph
        
        news_count = news_count + 1
            
    return output,news_count
```

This function Makes the API call with the keywords with **keywords**,**begin date** and **end date** passed to it. 
Note that the querry is made only under the Technology section.
It extracts only 3 data feilds from the json which are **snippet** , **abstract** and **lead_paragraph**