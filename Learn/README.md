Whenever you want to start this process for a new project, open the learning_plan_prompt_template.md file in a text editor. Your only task is to fill in the bracketed [...] placeholders in section 1.2 with the details of your new project.

  For example, if you wanted to learn a hypothetical Python project named "Data-Analyzer", you would change this:

  Before:

   1 **1.2. Project Context Analysis:**
   2 Begin by performing a deep analysis of the target software project located at the path `[Specify the path to the project, e.g.,
     /app]`. The project's primary language is `[Specify language, e.g., C++]` and it uses key technologies such as `[Specify
     technologies, e.g., CMake, Raylib]`.
   3
   4 ... the plan must be designed to guide a learner with the profile of: `[Specify target audience, e.g., "An absolute beginner with n
     prior programming experience"]`.

  After:

   1 **1.2. Project Context Analysis:**
   2 Begin by performing a deep analysis of the target software project located at the path `/home/user/projects/data-analyzer`. The
     project's primary language is `Python` and it uses key technologies such as `Pandas, Matplotlib`.
   3
   4 ... the plan must be designed to guide a learner with the profile of: `"An intermediate Python programmer who is new to data scienc
     libraries"`.

  Step 3: Start the Process

  Once your template is edited and saved, you simply:
   1. Copy the entire, edited text from your learning_plan_prompt_template.md file.
   2. Paste that text directly into the Gemini CLI as a new prompt and send it.

Step 4: Interact

I will recognize the detailed instructions and begin the analysis of your new target project, starting the interactive, week-by-week process for you all over again.
