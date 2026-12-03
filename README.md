# Chinese Textbook Generator

[中文](#中文)

Build Chinese teaching materials from repeatable templates. Teachers and curriculum developers can generate a themed Markdown manuscript without an AI key, then use the Typst pipeline to typeset a PDF. The repository includes vocabulary, dialogues, grammar, and exercise templates. Review examples, HSK labels, and answers before sharing them with learners.

## Try a sample without an API key

From the repository root, run `python3 generate_books_enhanced.py 51` with Python 3.13 (the version used in CI). This writes the job-search Chinese sample under `output/` and prints its filename. Open the Markdown to inspect the chapter structure. This command uses the standard library and does not call a model. Use a fresh checkout if you already have generated files: rerunning overwrites the selected output. Running without a number generates books 51–70.

## Choose a pipeline

| Entry | What it does |
| --- | --- |
| [`generate_books_enhanced.py`](generate_books_enhanced.py) | Generates themed Markdown for books 51–70 from bundled templates. |
| [`generate.sh`](generate.sh) → [`v3-typst/generate.py`](v3-typst/generate.py) | Current PDF pipeline. Uses a Markdown parser, content filter, and Typst templates. |
| [`compile_books_51_70.sh`](compile_books_51_70.sh) | Compiles the existing themed manuscripts in `output/` as a batch. |
| [`v2-weasyprint/`](v2-weasyprint/) | Earlier HTML / WeasyPrint pipeline and glossary tests. |
| [v1 live generation guide](v1-pipeline/z-turns-chinese/README.md) | Optional Claude API pipeline. Supply `ANTHROPIC_API_KEY` through your shell or secret manager, and use synthetic or approved source material. Real generation sends prompts to an external service and can cost money. |

For PDF work, install the [Typst CLI](https://typst.app/) and `python -m pip install -r v3-typst/requirements.txt`. Run `bash generate.sh --help` for the `textbook`, `hsk`, and `validate` commands. The HSK command needs the matching source tree; the repository does not bundle a complete HSK corpus. `validate` actually compiles the Markdown and can write a PDF under `v3-typst/output/`; it is not a read-only linter. The v1 [content source example](v1-pipeline/z-turns-chinese/content_source_example.py) shows where to add your own material.

The six provider design notes in the root are proposals and prompt references, not six supported production integrations. Use the included scripts as a starting point and adapt the book maps and content to your course.

## Verify a change

Run the checks in [CI](.github/workflows/tests.yml) from the repository root. These checks do not call a live model.

```bash
python -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements-dev.txt -r v3-typst/requirements.txt
ruff check .
python -m unittest discover -s v2-weasyprint -p 'test_*.py'
(cd v3-typst && python -m pytest -q)
python -m unittest discover -s tests -p 'test_*.py'
```

The tests cover the glossary, parser, renderer, content filter, import side effects, and agreement with CI. For a PDF intended for learners, also open the result and check fonts, pagination, exercises, and answers. Do not publish private teaching material or credentials. Report security issues via [SECURITY.md](SECURITY.md).

## 中文

[English](#chinese-textbook-generator)

本仓面向中文教师和课程开发者。先用模板生成主题教材 Markdown，再按需用 Typst 排成 PDF。教材模板包含词汇、对话、语法和练习。发给学员前，请人工检查例句、HSK 标签和参考答案。

**无密钥试用：** 在仓库根目录用 CI 的 Python 3.13 运行 `python3 generate_books_enhanced.py 51`。脚本使用标准库，把求职中文样章写进 `output/` 并打印文件名。再次运行会覆盖同名文件；不传书号会生成第 51–70 本。无需调用模型，也无需安装 Typst 才能查看 Markdown。

**排版与模型：** PDF 路径是 [`generate.sh`](generate.sh) → [`v3-typst/generate.py`](v3-typst/generate.py)。装好 [Typst CLI](https://typst.app/) 和 Python 依赖后，运行 `bash generate.sh --help` 查看命令。`hsk` 需要相应级别的内容目录，本仓没有完整的 HSK 语料；`validate` 会实际编译 PDF，不是只读检查。`v2-weasyprint` 是历史排版方案；实时生成见 [v1 指南](v1-pipeline/z-turns-chinese/README.md)，会发送提示词并可能计费。根目录六份模型方案是设计参考，不代表六家接口都已接通。

**维护验证：** 从仓库根目录运行。测试不调用真实模型；需要发教材时，另打开 PDF 检查版面和教学内容。

```bash
python -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements-dev.txt -r v3-typst/requirements.txt
ruff check .
python -m unittest discover -s v2-weasyprint -p 'test_*.py'
(cd v3-typst && python -m pytest -q)
python -m unittest discover -s tests -p 'test_*.py'
```

## License and related projects

Maintained by [Tony Sheng](https://github.com/shengdabai).

[MIT License](LICENSE) · [HSK Prep Platform](https://github.com/shengdabai/hsk-prep-platform) · [Chinese Mission](https://github.com/shengdabai/chinese-mission) · [Chinese Character Content](https://github.com/shengdabai/Chinese-character-content)
