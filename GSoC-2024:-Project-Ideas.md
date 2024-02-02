# Projects

Lean is one of the leading proof assistants, and Paperproof is a new theorem proving interface for Lean.

Unlike traditional proof assistant interfaces, Paperproof shows not only the current proof state (currently available hypotheses, and the goal we are currently trying to close), but the full history of the proof. In this sense, Paperproof notation combines the best of all worlds - it's perfectly formal like any Lean proof, it has a rich 2D structure like Gentzen Tree proofs, and it's readable like natural language proofs.

## Project 1: Integrate Paperproof with Coq

### Description

Are there visualisations similar to Paperproof in other proof assistants? Coq has ProofTree (2011) and Traf (2018), however both of these systems were rather experimental/proof-of-concept works, and they are not actively supported at the moment. We think other proof assistants could benefit from Paperproof, and this project is concerned with making Paperproof work for Coq.

Like [mentioned](https://youtu.be/DWuAGt2RDaM?si=DzWxW9XVhmTtWB1v&t=533) in our Lean Together 2024 talk, Paperproof is built in such a way that integrating it with other proof assistants and other editors is straightforward. When you look at our root folder, you will see `/lean`, `/extension` and `/app` subfolders. In `/lean` folder, we keep our Lean parser; in `/extension` folder, we keep code for our VSCode extension; and in `/app`, we keep our rendering engine written in React. In order to make Paperproof work with Coq, you would need to write Coq parser (note: take a look at [Traf](https://github.com/hide-kawabata/traf), you should be able to glean some inspiration from their implementation of Coq parser), and slightly adjust Coq's VSCode extension, like shown on the following image.  

<div align="center">
  <img width="780" alt="image" src="https://github.com/Paper-Proof/paperproof/assets/7578559/0dd2ad75-44e0-40db-b09d-b1d85fcf4dd8">
</div>

### Expected Outcomes

We expect a fully working Coq-Paperproof integration.
Instead of tests, we expect `Examples.v` file that shows a number of Coq theorems together with their proofs - it should be clear which proofs work and which do not (and we should understand why implementing parsing for these proofs was difficult).
We also expect gifs and images showing Coq-Paperproof in action.

### Skills Required

- Coq (required)
- Javascript (nice to have)

### Details

**Mentors**: Evgenia Karunus, Anton Kovsharov  
**Size of project**: Large (350 hours)  
**Difficulty**: Hard


## Project 2: Integrate Paperproof with Isabel/Metamath/any other proof assistant

### Description

We are also open to integrations with other proof assistants - feel free to suggest your own. When writing the proposal for the integration with your proof assistant of choice, please describe how you plan to do it, e.g. whether there exists some analogue of Lean's `InfoTree` in your proof assistant of choice.

### Skills Required

- experience with a proof assistant of your choice (required)
- Javascript (nice to have)

### Details

**Mentors**: Evgenia Karunus, Anton Kovsharov  
**Size of project**: Large (350 hours)  
**Difficulty**: Hard


## Project 3: Integration of Paperproof with Neovim and Emacs

### Description

Besides VSCode, Lean 4 is also supported by Neovim ([link](https://github.com/Julian/lean.nvim)), and Emacs ([link](https://github.com/leanprover/lean4-mode)) text editors.  
To implement support for Paperproof in a new text editor, you would need to rewrite code in the `/extension` folder.

*Note: you can apply for both Neovim and Emacs integration projects at the same time, or you can only apply for one.*

### Expected Outcomes

Fully working Neovim-Paperproof extension, fully working Emacs-Paperproof extension, or both - depending on the size of the project you choose.

### Skills Required

- Language Server Protocol
- Lua (if you want to write the extension for Neovim)
- Lisp (if you want to write the extension for Emacs)

### Details

**Mentors**: Evgenia Karunus, Anton Kovsharov  
**Size of project**:  
- Only Neovim - Small (90 hours)  
- Only Emacs - Small (90 hours)  
- Both - Medium (175 hours)  

**Difficulty**: Easy


## Project 4: Suggest theorems using Loogle

### Description

Loogle ([link](https://github.com/nomeata/loogle)) is a search engine for existing Lean and Mathlib theorems.  
This project is about integrating Loogle with Papeproof. It should be possible to select multiple hypotheses and goals in Paperproof by cmd-clicking on them, and have Loogle suggest theorems that match this signature.  
One challenging/interesting part of this project is that you will need to parse Lean's expressions and decide how to best supersede some of its subexpressions with `_` so that Loogle returns interesting/relevant results.  

### Expected Outcomes

We expect a PR to Paperproof that makes it possible to require Loogle suggestions.

### Skills Required

- experience with theorem proving in any proof assistant (required)
- Lean (required)
- Javascript (required)
- React (desirable)
- experience using Loogle (desirable)

For this project we expect you not only to be familiar with Lean as a language, - we expect you to have interacted with theorem provers as a proof writer. You should be able to predict what interface proof assistant users would find most conductive to their theorem writing.

### Details

**Mentors**: Evgenia Karunus, Anton Kovsharov  
**Size of project**: Large (350 hours)  
**Difficulty**: Medium



## Project 5: Implement inductives visualization

### Description

Lean and many other functional languages have a data structure called `inductive`. It's possible to visualise this data structure as a number of series and parallel connections. Using Javascript, we can make exploring this data structure comfortable - if we're interested in particular constructor of this inductive, we can expand it by clicking on it. To the best of our knowledge, there are no visualisations of inductives in any other systems, so this project is interesting conceptually.  
To start with this project, we would suggest you to read "Theorem Proving in Lean 4" ([link](https://leanprover.github.io/theorem_proving_in_lean4/inductive_types.html)), in particular about the `.rec` function.  
We would also suggest you to inspect how Papeproof renders `cases` on complex inductives (you can see that in our Readme, or [in our video tutorial](https://youtu.be/q9w1djIcCvc?si=vkdD47CojYW9aphv&t=324)).

### Expected Outcomes

We expect extension of Papeproof that would allow Paperproof users to hover over/click on a particular inductive, and explore it in VSCode's webview.

### Skills Required

- Lean (required)
- Javscript (required)  
- React (desirable)

### Details

**Mentors**: Evgenia Karunus  
**Size of project**: Small (90 hours)  
**Difficulty**: Medium



<div align="center">
<img width="60px" src="https://github.com/Paper-Proof/paperproof/assets/7578559/58f24cf2-4336-4376-8738-6463e3802ba0">
</div>