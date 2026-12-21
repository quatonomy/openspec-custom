
## INSTALL

#### MacOS
1. ````brew install openspec````
2. **Optional**: Place a copy of templates/team-definitions.md under src/ to assist with context when working with multiple repo's.
3. **Optional**: Connect Linear MCP.

#### Windows
1. Throw out Windows machine
2. Get a Mac
3. Return back to MacOS install steps

## HOW TO USE

### 0.1 Recommendations
**Artifact Management**
- Manage artifact in a new branch
- Once the change has been executed, verified and signed off for production then delete the branch
- If converting proposal into Linear issues, then artifacts do not need to be archived for extended periods of time or merged into the main branch, the issues should represent the change entirely
- This will prevent cross-team confusiong over artifacts and remove any conflicts when merging in updates to the monorepo
### 1. Explore
````/openspec-explore````
- Assists in taking idea and forming high level view of change before starting a formal proposal

### 2. Propose
````/openspec-propose````
- Prompts for clarification of change
- Constructs specs, proposal, design and tasks

#### Optional:

````/proposal-to-linear````
- Saved prompt to turn the OpenSpec proposal into Linear Issues

### 3. Develop
- Use AI to help constuct high quality code layers
- Do not hand over coding tasks entirely to AI
- Engineers are accountable for code, not AI
- Engineers must have context of code to make high quality decisions
- Engineers that spend a large % of time reviewing AI code will fatigue and quality will reduce
- Engineers that are bored will be less creative and innovative

If risks are understood an option to use is 'apply' to automatically construct the code via openspec, not recommended for production code.
````/openspec-apply-change````

### 4. Archive
````/openspec-archive````
- Archives the change
- Sync's specs & updates relevant docs

## LATEST APPROVED VERSION

````openspec@v2.1.1````
https://openspec.dev/docs/installation
