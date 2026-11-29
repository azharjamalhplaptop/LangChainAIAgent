# LocalAIAgentWithRAG

Steps:

1. python -m venv venv 
2. venv\Scripts\activate
3. pip install -r requirements.txt 
4. ollama pull llama3:latest 
5. ollama pull mxbai-embed-large
6. pip install -U deepeval requests
7. pip install deepeval ollama  
8. deepeval --version  
9. deepeval set-ollama --model=llama3:latest
10. $env:LOCAL_MODEL_NAME = "llama3:latest"    
11. $env:LOCAL_MODEL_BASE_URL = "http://localhost:11434"   
12. python main.py
