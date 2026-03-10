#!/bin/bash
PORT=8000
echo "Starting web server on port $PORT"
python3 -m http.server $PORT
