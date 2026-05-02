# Architecture

## Role in the System
Resume Content Engine sits between application strategy and final resume generation.

- Upstream: job analysis / application strategy
- Current package: content construction
- Downstream: final tailoring, formatting, and document generation

## Internal Layers
1. **Mode Selection**
   - chooses the dominant resume mode
2. **Section Architecture**
   - decides which sections exist and in what order
3. **Bullet Engine**
   - rewrites weak bullets into achievement language
4. **Quantification Engine**
   - adds exact metrics or defensible estimates
5. **Technical Optimization Layer**
   - applies role-specific strengthening when the target role is technical

## Design Principle
Quantification is not a separate product layer. It is part of bullet construction.

Technical optimization is not a separate product either. It is a conditional mode applied on top of the same content engine.
