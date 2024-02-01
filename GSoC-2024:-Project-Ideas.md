# Projects

## Project 1: Integrate Paperproof with Coq

### Description

Paperproof is built modularly, and integrating it with other proof assistants should be straightforward.  
Like [mentioned](https://youtu.be/DWuAGt2RDaM?si=DzWxW9XVhmTtWB1v&t=533) in our Lean Together 2024 presentation, Paperproof is built in such a way that integrating it with other proof assistants and other editors is straightforward.  

When you look at our root folder, you will see `/lean`, `/extension` and `/app`.  

<img width="226" alt="image" src="https://github.com/Paper-Proof/paperproof/assets/7578559/1a887807-3102-4bb9-ada2-968e81c4e7c1">

In `/lean` folder, we keep our Lean parser; in `/extension` folder, we keep code for our VSCode extension; and in `/app`, we keep our rendering engine written in React. In order to make Paperproof work with Coq, you would need to write Coq parser (note: take a look at [Traf](https://github.com/hide-kawabata/traf), you should be able to glean some inspiration from their implementation of Coq parser), and slightly adjust Coq's VSCode extension, like shown on the following image.  

<img width="800" alt="image" src="https://github.com/Paper-Proof/paperproof/assets/7578559/0dd2ad75-44e0-40db-b09d-b1d85fcf4dd8">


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


## Project 3: Implement travel in-between theorems

### Description

Implement jumping between theorems like here
https://youtu.be/DWuAGt2RDaM?si=z2xcU-I2tx8cc9V7&t=1335 

### Details

**Mentors**: Evgenia Karunus, Anton Kovsharov  
**Size of project**: Medium (175 hours)  
**Difficulty**: Medium


## Project 4: Integration of Paperproof with Neovim and Emacs

### Description

Besides VSCode, Lean 4 is also supported by Neovim ([link](https://github.com/Julian/lean.nvim)), and Emacs ([link](https://github.com/leanprover/lean4-mode)) text editors.  
To implement support for Paperproof in a new text editor, you would need to rewrite code in the `/extension` folder.

*Note: you can apply for both Neovim and Emacs integration projects at the same time, or you can only apply for one.*

### Expected Outcomes

We expect fully working extensions.

### Skills Required

- Language Server Protocol
- Lua (if you want to write the extension for Neovim)
- Lisp (if you want to write the extension for Emacs)

### Details

**Mentors**: Evgenia Karunus, Anton Kovsharov  
**Size of project**:  
- Only Neovim: Small (90 hours)  
- Only Emacs: Small (90 hours)  
- Both: Medium (175 hours)  

**Difficulty**: Easy
