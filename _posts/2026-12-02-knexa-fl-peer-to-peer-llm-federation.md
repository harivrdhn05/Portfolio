---
layout: post
title: "Learning to Collaborate: Orchestrated-Decentralized Peer-to-Peer LLM Federation"
summary: "How KNEXA-FL learns which models should collaborate, without a central aggregator or shared private data."
---

I completed my 4-1 semester today and finally have some time free. But the break won't last long, because I have to start preparing again for placements, while also looking after my research project. In my next blog, I'll be writing about that project. For now, here's something I read in between.

While exploring recent research on Federated Learning, I came across an interesting paper titled **"Learning to Collaborate: An Orchestrated-Decentralized Framework for Peer-to-Peer LLM Federation."** The paper introduces **KNEXA-FL**, a framework that addresses an important challenge in collaborative AI: how can different organizations improve their Large Language Models without sharing private data or relying on a central model aggregator?

## The problem with random peer selection

Traditional decentralized federated learning allows models to communicate directly, but often uses random peer selection. This can lead to ineffective knowledge sharing, especially when models have different architectures and learn from different types of data.

## The KNEXA-FL approach

KNEXA-FL introduces a Central Profiler/Matchmaker (CPM) that learns which models should collaborate. Importantly, this profiler does not access or aggregate the models themselves. It only uses abstract agent profiles to recommend collaborations, while the actual knowledge exchange happens directly between peers.

## Learning better pairings with LinUCB

What I found particularly interesting is how the framework uses **LinUCB**, a contextual bandit algorithm, to learn better peer pairings from previous collaboration results. Instead of randomly connecting models or simply choosing the most different ones, it learns to balance diversity and compatibility.

## Results

The paper reports around a 50% relative improvement in Pass@1 compared with random P2P collaboration on its code-generation experiments. It also demonstrates stable performance where a centralized distillation baseline experienced a significant collapse.

## Limitations

These results are promising, although the experiments are based on specific model configurations and simulated clients, and further validation is needed at larger scales and under realistic network conditions.

## The broader idea

The broader idea is meaningful: in decentralized AI, collaboration is not just about sharing knowledge, but also about learning who should collaborate with whom.

Tags: #FederatedLearning #DecentralizedAI #LLM #MultiAgentAI #PeerToPeer #AIResearch #MachineLearning
