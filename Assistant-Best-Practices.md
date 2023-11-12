# Best Practices for Assistants (Agents) 

## Instructions

## Functions/Actions/Tools

## Documents/Retrieval

The current version of the new Open AI Assistant API document retrieval functionality is not reliably retrieving the attached documents and confabulates responses. Following a similar approach as function calling yields better results. By providing additional document definitions the Assistant refers to the right documents before responding to the instructions.

```
documents:
  - file: Name of the file
    description: Description of the file
    keywords:
      - keyword 1
      - keyword 2
```

Here is a [gist](https://gist.github.com/streichsbaer/c20fef85495fcc4bb3685658863ce1a9) with the updated instructions.

More information can be found in the [related discussion](https://github.com/daveshap/OpenAI_Agent_Swarm/discussions/1#discussioncomment-7543046). 

