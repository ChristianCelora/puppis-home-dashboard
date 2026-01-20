# ADR-01: Environment

## Date
2025-01-20

## Status
Accepted

## Context
Choose the environment

## Decision
Testing laravel sail in a container. This doesn't require to install things on the pc (like composer).
The environment should be used both in local and production env

## Consequences
Sail use `php serve` that handles only one connection to the same instance. We need to use an apache server or kubernetes if we need to scale up