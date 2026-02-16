> **Note:** We encourage using TinaCMS to make content changes so you can take advantage of live preview and branch/PR management.  
> See the wiki [how to edit rules in TinaCMS](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/How-to-Edit-Rules-(Tina)#how-to-edit-rules-using-tinacms).  
>  
> If you notice any issues when editing in TinaCMS, feel free to YakShaver it 🐂


## Component index

- [boxEmbed](#boxembed)
- [imageEmbed](#imageembed)
- [youtubeEmbed](#youtubeembed)
- [emailEmbed](#emailembed)

> **Note:** Headings, lists, tables and code blocks are still written in normal Markdown.

💡 **Tip:** The content inside `body={<></>}` supports Markdown - you can make text **bold**, _italic_, add lists, or links.

---

## boxEmbed

Use this to show a **box** for tips, notes, or examples.

**Available box types (variant):**
- `greybox` - general information
- `highlight` - yellow highlight box
- `info` - informational tip with icon
- `todo` - red "todo" box
- `china` - box with a China flag icon
- `codeauditor` - used for CodeAuditor promotion
- `warning` - use with caution
- `tips` - helpful hint or best practice

**Example:**
```mdx
<boxEmbed
  style="greybox"
  body={<>
    Hi Bob,

    Cleaning my inbox...
    Checked and this task was already done a few months ago
  </>}
  figurePrefix="good"
  figure="Informing a task was already done"
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/ee838617-e422-4732-8f47-b8a806ba117c" />

💡 *Tip:* Change `style="greybox"` to `highlight`, `info`, etc. to change the box type.

---

## imageEmbed

Use this to add **images with captions** and control the size.

**Options:**
- `size` can be `small`, `medium`, or `large`
- `showBorder` can be `true` or `false`

**Example:**
```mdx
<imageEmbed
  alt="Team working together"
  size="large"
  showBorder={false}
  figurePrefix="none"
  figure="Example caption"
  src="/uploads/rules/rule/example.jpg"
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/96a361fc-ddf3-4245-b03e-50eac898f5e4" />


💡 **Tip:** When using an internal image, the path should follow this format: /uploads/rules/{rule-folder}/{image-name}

---

## youtubeEmbed

Use this to embed a **Youtube video**.

**Example:**
```mdx
<youtubeEmbed
  url="https://www.youtube.com/embed/0ugMkda9IBw"
  description={"Video: This Will Make You Better than 99% ChatGPT Users (6 min)"}
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/6b9b80a4-4558-4120-ad1d-9f43f5562827" />


---

## emailEmbed

Use this when you want to show a **formatted example email template**.

**Example:**
```mdx
<emailEmbed
  from="Adam Cogan"
  to="XXX"
  cc="YYY"
  bcc="ZZZ"
  subject="{{EMAIL SUBJECT}}"
  body={<>
    ## Hi XXX,

    This is an example email body that shows how to format emails in rules.
  </>}
  figurePrefix="good"
  figure="Nice email template"
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/53bccffa-d744-433a-baa0-64ff47cf4e29" />
