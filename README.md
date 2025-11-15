## Pull and run an Image
`docker exec -it ollama ollama run llama3`

## List all images
`docker exec -it ollama ollama list`

## Requests with curl 

curl http://localhost:11434/api/generate -d '{
  "model": "llama3.0",
  "prompt": "Give me a tight summary of the Docker networking model."
}'
