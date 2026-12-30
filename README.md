# Nikos Mavrapidis

I'm a software engineer in Athens, working in Earth observation on satellite data discovery. In my own projects I build search and RAG systems and measure whether they help. I started in C and C++ on telecom networking software, then worked in Java and test automation.

[LinkedIn](https://www.linkedin.com/in/nikolaos-mavrapidis)

## Search and recommendation

- **Before and after reading.** Does reading help a small AI model judge scientific claims? A local RAG chat answers from memory, then again after reading three abstracts. It matched expert labels on 46% of 188 claims from memory and 76% after reading. Always answering "supported" would get 66%. [Four recorded conversations](https://nikosmav.github.io/scifact-rag/) · [Code and evaluation](https://github.com/NikosMav/scifact-rag)
- **Netflix Catalog Search.** Six ways to search 7,787 titles by plot, cast or setting. For "British gangster series set after the First World War", reranking brought *Peaky Blinders* from outside the top ten to first. Combined search with reranking beat keyword search on 27 of 30 test queries, with relevance graded by an LLM. [Compare the rankings](https://nikosmav.github.io/netflix-catalog-search/) · [Code and evaluation](https://github.com/NikosMav/netflix-catalog-search)
- **MovieLens Recommender.** Rate three films and get ten picks with reasons. For viewers with a rating history, the ranker scored 0.202 NDCG@10, against 0.120 for a standard item-based method. New viewers get a separate model that beats a most-popular list from three ratings. [Try it](https://nikosmav-movielens-recommender.streamlit.app/) · [Code and benchmarks](https://github.com/NikosMav/movielens-recommender)
- **Lope.** A recruitment CRM I co-founded with two others. Recruiters described a role and got a ranked shortlist with reasons for each match. I worked on the recruiter workspace, data access rules and releases, and improved the search engine's skill matching and recall. We ran it with a recruiting agency before pausing in September 2026. [Case study](https://nikosmav.github.io/lope-case-study/)

## Other work

- **Greece Landscape Colors.** How close are Greek landscapes to the colours of the army's camouflage? I measured 335 places from Sentinel-2 images. Only 6% of the land closely matches any of its three colours. [Interactive map](https://nikosmav.github.io/greece-landscape-colors/) · [Code and method](https://github.com/NikosMav/greece-landscape-colors)
- **Camelia Wellness Center.** A bilingual website with prices and appointment requests for a family-run spa in Mytilene. [Website](https://www.cameliawellnesscenter.com) · [Case study](https://github.com/NikosMav/camelia-wellness-case-study)

## University

BSc in Informatics and Telecommunications, National and Kapodistrian University of Athens (2017–2022). My thesis became an [interactive exhibit on ubiquitous computing](https://nikosmav.github.io/ubiquitous-computing.github.io/). I also keep two coursework projects online, both partly or fully teamwork: [database file structures in C](https://github.com/NikosMav/db-file-structures) and [nearest-neighbour search in C++](https://github.com/NikosMav/mnist-vector-search).
