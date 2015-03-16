# Introduction to Gneiss

Gneiss is an IRC statistics server. It analyses IRC channel logs and produces interesting statistics about them. These could be, e.g., who speaks the most or who writes the longest lines, or who is the most spoken-to person in the social graph of the channels.

## Goals & Motivation

Many current statistics programs are either slow or abandoned. It is my belief that the model of running statistics via a program that churns HTML files is a bit outdated. 

By implementing statistics as a web service, it is easy to integrate any sort of frontend to it: IRC bots, web apps or even other sort of statistics services.

Gneiss is written in Clojure, a fast functional language that can handle concurrency well. 