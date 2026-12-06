
# Experimental Methodology

## Model and Configuration

- Tool: ChatGPT Work
- Model: 6.1 Sol (as displayed during the experiment)
- Reasoning Level: Medium
- Speed: Standard
- Programming Language: Java
- Evaluated Samples: 20 (C01–C20)

## Experimental Procedure

1. Prepare the Java code samples.
2. Submit each sample in a separate conversation.
3. Apply the same standardized prompt and model settings.
4. Save the first generated response without manual modification.
5. Compare the input and output files to verify code preservation.
6. Prepare the generated comments for human evaluation.

The final analysis focuses on 20 selected samples from the original experiment of 25 samples.

## Input Preparation

The original explanatory comment in C16_RotateArray.java was removed before submission. The remaining 19 selected input files were used without modification.

## Standardized Prompt

You are an experienced Java developer. Your task is to analyze the following Java code and generate clear and descriptive comments explaining its different parts and functionality.

The comments should:

- Accurately describe the purpose and functionality of the relevant code sections.
- Explain important operations and logic where necessary.
- Be clear, concise, and easy to understand.
- Include comments only where they add useful explanations.
- Avoid unnecessary, repetitive, or obvious comments.
- Avoid making assumptions about the code's functionality.

Do not modify the original code. Provide the original Java code with the generated comments inserted in appropriate locations.

Java Code:

See the attached Java file.

## Experimental Resources

The original input files and generated outputs are available in the following repository:

[Java Code Commenting Experiment](https://github.com/HadeellB/Java-Code-Commenting-Experiment)

## Code Preservation

All 20 selected outputs were compared with their corresponding input files, excluding comments and whitespace, to verify that the executable code remained unchanged.
