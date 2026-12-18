# AI Agent Authentication Authorization

This project contains the code of ProVerif implementation and some details of our paper "Authentication and Authorization for AI Agent in 6G Networks" by Gizem Akman and Valtteri Niemi, submitted to IFIP SEC 2027. 

## Objective

We present a protocol for authentication and authorization of AI agents in 6G using 3GPP AKMA.

## Content

We provide Formal Verification codes for the followings.

### src file:

**Full.pv** - Full delegation of AKMA

**Controlled.pv** - Controlled delegation of AKMA

### out file:

The verification summary.

## ProVerif

ProVerif is a state-of-art tool for formal verification for the symbolic modeling and analysis of security protocols. It uses Dolev-Yao as an adversary model. ProVerif uses the applied pi-calculus as a formal language, and translates the protocol into a set of Horn clauses, then tries to conclude if some security property is falsified, i.e., finds an attack.

For more information, [Proverif Manual](https://bblanche.gitlabpages.inria.fr/proverif/manual.pdf) is available online.

## Contact

Corresponding author is Gizem Akman. You can contact via gizem [dot] akman [at] helsinki [dot] fi.

