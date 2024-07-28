Welcome to the reqtrackmanager-spec wiki, this page is incorporates changes to the specifications (ie change requests), during development of the initial iteration of the system.

28th July 2024
- There will no longer be stage locking, all new requirements will need to go through that change request procedure.
    :- The reason for this is mainly for consistency. I was just going through the change request process, and it seems confusing having to cope with new requirements that sometimes pass through change request procedure while others don't depending on if a stage/version is locked. It then gets complex if a change is requested to an unlocked/unapproved stage (does the requirement need a change request or not for this?).
    :- Removing this scoping phase of a stage/version, and pushing it through the change request path, also significantly reduces complexity in the user interactions.