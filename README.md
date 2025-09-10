# Business_record_chatbot
from langchain_experimental.agents.agent_toolkits import create_pandas_dataframe_agent
from langchain_groq import ChatGroq
import pandas as pd

# my csv file path
csv_file = "large_business_data.csv"

# Load the CSV into a pandas DataFrame
df = pd.read_csv(csv_file)

# Using Groq LLM here
llm = ChatGroq(model="llama-3.1-8b-instant", groq_api_key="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")

# Make Agent
agent = create_pandas_dataframe_agent(llm, df, verbose=True, allow_dangerous_code=True)

print("Business Chatbot is ready! (type 'exit' to quit)\n")

# Interactive Loop
while True:
  query = input("You: ") # User Question adding here
  if query.lower() in ["exit", "quit", "bye"]:
    print("Chatbot: Goodbye!")
    break

  try:
    response = agent.run(query)
    print(f"Chatbot: {response}\n")
  except Exception as e:
    print(f"Error: {e}\n")


    
