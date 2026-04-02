# CarePath-AI

## Setup

Clone repo

```bash
git clone https://github.com/Shprotya/CarePath-AI
```


Go into folder

```bash
cd CarePath-AI
```

Sync project to current dependencies:

```bash
uv sync
```

Run the main.py script:

```bash
uv run main.py
```


> [!IMPORTANT]
> if you ever install a package with `uv add <package_name>`,
>
> **Run `uv sync` to synchronize current project dependencies**
>
> PLEASE inject `system_prompt.md` into chat context when prompting, so that LLMs are spot on when writing the code, constantly referring to this file as "the source of truth". Use in conjunction with `CONVENTIONS.md` => to follow the project conventions.
> 
> *Feel free to change as required*
