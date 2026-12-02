# llm-archives

### Instructions

Click the "Use this template" button for this repository and choose "Create a new repository". You can give it the same name (llm-archives).

Once it's ready, go to [Groq](https://console.groq.com/keys) and follow the directions to get an API key. You'll need to login (or create an account if you don't have one).

Copy the API key value and then click on the Settings of your GitHub repository and click on "Secrets and variables" on the left side, then choose "Codespaces"

Click the green "New Repository Secret" button and paste your API Key into the "Secret" box, then put GROQ_API_KEY in the Name box above it. Click "Add Secret" and click on the name of the repository to return to the main page.

From there, click the green "Code" button and create a new Codespace in the Codespaces tab.

In the Terminal type the following: pip install requests groq beautifulsoup4 feedparser and hit enter.

Then type: python get_stories.py

You should see a file called maryland_matters_posts.json appear. Let's look at it. It contains some details of recent Maryland Matters stories.

Back in the Terminal, type: python entity_extraction.py and watch the output.

Reflection: The categorization results correctly idenified  all six people mentioned in the article and all of the orgnazation names from the story. However, it failed to list any places since there were no physcial locations mentioned in the article. This shows AI falling short to provide nuance to teh questions I was looking at. While there are no geographic locations mentioned, the article does allude to places like the DTWS finale and a family Thanksgiving photoshoot. These places might be more abstract but provide impirtant context for the article. HerCampus could use this type of collection in their archives to help journalists with sourcing and story ideas. If AI could catgroize people differently based on sources with interviews versus featured celebrities, journalists could search through soruces to interview through the archives and think about what celebrities typcially get featured in HerCampus articles to brainstorm new topics to cover. This categorization is similar to what I've been working on for our group project AI indexing tool which can help editors look at their newsroom coverage from a broader perspective to evaulate if the topics and areas the newsroom is covering. 