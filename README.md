# smartkeke-ride-backend
Real-time ride coordination backend platform built with FastAPI, PostgreSQL, and WebSockets.

Problem

Urban transportation systems require real-time coordination between riders and drivers, but traditional platforms struggle with scalability, low-latency communication, and efficient matching.

This project implements the backend infrastructure for a ride coordination platform similar to Uber or Bolt, supporting real-time ride requests, driver matching, and event-driven updates.

Architecture
Rider App
   ↓
REST API (FastAPI)
   ↓
Ride Matching Engine
   ↓
PostgreSQL Database
   ↓
Redis Cache
   ↓
WebSocket Server
   ↓
Driver Updates
Tech Stack

Backend

Python

FastAPI

Real-Time Communication

WebSockets

Database

PostgreSQL

Caching

Redis

Infrastructure

Docker

REST APIs

How to Run

Clone repository

git clone https://github.com/UjoatuChisom/smartkeke-ride-backend.git
cd smartkeke-ride-backend

Install dependencies

pip install -r requirements.txt

Start database

docker-compose up -d

Run server

uvicorn main:app --reload
