### PDM
[https://api.flowzdigital.com/pdmnew/pdm](https://api.flowzdigital.com/pdmnew/pdm) { headers: authorization, vid }

* GET { query_string_params: source, $limit, $skip and others }, { params: language }
  * Response
    > {"took":5,"timed_out":false,"_shards":{"total":5,"successful":5,"skipped":0,"failed":0},"hits":{"total":932,"max_score":0,"hits":[{"_index":"pdm1","_type":"product","_id":"a2a40e10-17da-11e8-a1bc-f349bccc39a5","_score":0,"_source":{"sku":"2080"}}]}}

* POST
  * Request 
    >  {'query' : {'bool' : {'filter' : {'bool' : {'should' : [{ 'bool' : {'must' : [{ 'match' : {'country' : country} }]}}]}},'must': {'match_all': {}}}}}

  * Response
    > as per elastic query query, all the product details API will give results 
