# FastAPI WebSocket Chat Application

This is a simple chat application built with FastAPI and WebSockets. It allows multiple clients to connect and exchange messages in real time through a web interface.

## Features
- Real-time chat using WebSockets
- Simple HTML frontend
- Unique client IDs for each user

## Requirements
- Python 3.8+
- [FastAPI](https://fastapi.tiangolo.com/)
- [Uvicorn](https://www.uvicorn.org/) (ASGI server)

## Installation

1. **Clone the repository** (if needed):
	```sh
	git clone <your-repo-url>
	cd fastapi+websocket
	```

2. **Install dependencies:**
	```sh
	pip install fastapi uvicorn
	```

## Running the Application

1. **Start the FastAPI server:**
	```sh
	uvicorn main:app --reload
	```

2. **Open your browser and go to:**
	[http://localhost:8000](http://localhost:8000)

3. **Start chatting!**
	- Open multiple browser tabs/windows to simulate multiple clients.

## Project Structure
```
fastapi+websocket/
├── main.py        # FastAPI application with WebSocket support
├── README.md      # Project documentation
```

## License
MIT
