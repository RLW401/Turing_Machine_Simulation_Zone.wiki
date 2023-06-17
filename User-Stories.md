### Turing Machines

1. As a user, I want to be able to create a Turing machine with a descriptive name, so that I can easily identify and manage my machines.
2. As a user, I want to specify a blank symbol for the machine's tape, choosing from a dropdown list, so that I can customize the appearance of the tape.
3. As a user, I want to define the alphabet of non-blank symbols that my Turing machine can read and write, ensuring it contains at least one character and doesn't include the chosen blank symbol.
4. As a user, I want to set an initial tape configuration for my Turing machine, including non-blank symbols interspaced with blanks, allowing me to start the machine with a specific input.
5. As a user, I want the read/write head of a newly initialized machine with a non-blank tape to always start scanning the leftmost non-blank symbol, ensuring consistent behavior.

### Editing Turing Machines

1. As a user, I want to be able to edit the properties of a Turing machine, including its name, blank symbol, alphabet, and initial tape, so that I can update and modify the machine as needed.
2. As a user, I want to add internal states to my Turing machine, assigning them short codenames or descriptive names, enabling me to define complex behavior.
3. As a user, I want to specify the initial state and, optionally, the halting state of my Turing machine, ensuring proper configuration before creating machine instructions.
4. As a user, I want the ability to delete any Turing machines I have created, providing a way to remove unwanted or unnecessary machines from my account.

### Machine Instructions

1. As a user, I want to create machine instructions for my Turing machine by specifying the current state and the scanned symbol that trigger the instruction, allowing me to define the behavior of the machine.
2. As a user, I want to specify the next state that the machine transitions to, determining the progress of the computation.
3. As a user, I want to define the symbol to be printed on the scanned square, ensuring it belongs to the machine's alphabet or else is the blank symbol.
4. As a user, I want to specify the head movement, allowing it to move to the square immediately to the left, the right, or remain on the current square for the next step of the computation. The only case in which I want the head to stop moving is if the next state of the machine is the halting state. 

### Editing Machine Instructions

1. As a user, I want the ability to update any of the properties of my machine instructions, enabling me to refine and modify the behavior of my Turing machine.
2. As a user, I want to delete any machine instruction associated with a Turing machine I own, providing flexibility to remove unnecessary or incorrect instructions.

### Collaborations

1. As a user, I want to invite another user to collaborate on my Turing machine by using their user ID or email, allowing us to work together on the machine.
2. As a user, I want the collaboration request to have a "pending" status until the invited user accepts or rejects it, ensuring clear communication and permissions.
3. As a user, I want to be able to accept or reject a collaboration invitation, allowing me to decide whether to participate in the collaboration or decline it.
4. As a collaborator, I want the ability to grant edit privileges to the other collaborator(s) on one or more Turing machines, facilitating joint editing and contribution.
5. As a collaborator, I want the option to dissolve a collaboration at any time, terminating the collaborative relationship and associated access rights.

### Comments

1. As a collaborator on a Turing machine, I want to add comments to the machine, allowing me to provide feedback, suggestions, or notes to other collaborators.
2. As a commenter, I want the ability to edit the comments I posted, enabling me to correct mistakes or update the content if needed.
3. As a commenter or the machine owner, I want to delete comments, providing a way to remove outdated or inappropriate comments from the discussion.
