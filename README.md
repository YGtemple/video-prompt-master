<div align="right">

**[English](README.md)** · [简体中文](README.zh-CN.md)

</div>

# video-prompt-master

**Original skill design: YGtemple**

Four prompt generators for video — commercial TVC, Song-dynasty pastoral, monumental Chinese, and high-energy action.

<sub>Skill · prompt generation</sub>

---

## The four sets

| Set | Target |
|---|---|
| Commercial TVC | product and brand spots |
| Song-dynasty pastoral | classical, restrained imagery |
| Monumental Chinese | large-scale, grand scale composition |
| High-energy action | fast-cut action sequences |

Each set is built around the vocabulary its target style actually uses, rather than one generic prompt shape adapted four ways.

## Structure

```
SKILL.md      the generation logic
references/   per-style vocabulary and examples
```

## Note

The prompts describe visual intent for a video model. What comes back depends on the model — this generates the instruction, not the result.

## License

MIT
