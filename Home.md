Welcome to the easy-data wiki!
# Crawler Service
## Base Crawler
- [ ] crawl specific url directly.
- [ ] crawl the whole site. input a url, depth of the pages to crawl (from 1 to 10), file types to include, file types to exclude
- [ ] crawl the detail pages from the list page.

# Parse Service
- [ ] support multi file types: html,txt,docx,pptx,xlxs,csv,md,js
- [ ] support PDF,images. may using OÇR or multimodal LLM, e.g. gpt4o

# AI Data Service
- [ ] Process the data by LLM(Large Lanaguge Model). The only thing to do is writing prompt
- [ ] Structor the output from the LLM, to make sure the unified format (json or xml)
- [ ] Support to check the quality of result comes from the LLM.

# WorkFlow Service
- [ ] Orchestrate workflow of different tasks: crawl task and data process task.
- [ ] Scheduler to execute the tasks.
- [ ] visualization to monitor the whole life of the tasks.