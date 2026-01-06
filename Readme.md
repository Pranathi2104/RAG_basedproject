# How to use this RAG AI Teaching assistant on your own data
## Step 1 - Collect your audios
Move all your audio files to the audios folder

## Step 2 - Convert mp3 to json
Convert all the mp3 files to json by running mp3_to_json

## Step 3 - Convert the json files to vectors
Use the file preprocessing_json to convert the json files to a dataframe with embeddings and save it as a joblib pickle

## Step 4 - Prompt generation and feeding to LLM
REad the joblib file and load it into the memory. Then create a relevant prompt as per the user query and feed it to the LLM