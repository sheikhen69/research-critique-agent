# research-critique-agent
# Research and Self-Critique Agent

A beginner agentic AI project, built after completing Andrew Ng's agentic AI course.

## What it does
1. **Tool use:** searches Wikipedia and fetches an article on a topic you choose
2. **Draft:** asks Gemini to write a short beginner-friendly summary
3. **Reflection:** asks Gemini to critique its own summary
4. **Research:** turns the critique into new Wikipedia searches to find what was missing
5. **Revision:** rewrites the summary using the critique and the extra research

## How to run it
1. Open the notebook in Google Colab
2. Get a free API key from Google AI Studio (aistudio.google.com)
3. Add the key to Colab Secrets with the name `GEMINI_API_KEY` and switch on Notebook access
4. Run the cells in order

## Built with
Python, Google Colab, the Gemini API, and the `wikipedia` library

## What I learned
- The extra research made in 5b made the final summary better because the agent not only fixed the mistakes but added more details to give the final version that professional and deeply researched look.
- If you enter a topic but you give the details about the topic, then what it will do is find the pages that match the topic you are looking for.
- Things I'd like to add are: Add a second critique and rewrite loop
                              Update topic search to handle unclear page names
