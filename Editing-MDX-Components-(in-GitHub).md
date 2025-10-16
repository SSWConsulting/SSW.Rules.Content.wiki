> **Note:** We encourage using TinaCMS to make content changes so you can take advantage of live preview and branch/PR management.  
> See the wiki [how to edit rules in TinaCMS](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/How-to-Edit-Rules-(Tina)#how-to-edit-rules-using-tinacms).  
>  
> If you notice any issues when editing in TinaCMS, feel free to YakShaver it 🐂


## Component index

- [introEmbed](#introembed)
- [asideEmbed](#asideembed)
- [imageEmbed](#imageembed)
- [figureEmbed](#figureembed)
- [youtubeEmbed](#youtubeembed)
- [emailEmbed](#emailembed)

> **Note:** Headings, lists, tables and code blocks are still written in normal Markdown.

💡 **Tip:** The content inside `body={<></>}` supports Markdown - you can make text **bold**, _italic_, add lists, or links.

---

## introEmbed

Use this for the **first section** of a rule - the short paragraph at the top that introduces the topic.

**Example:**
```mdx
<introEmbed
  body={<>
    The best way to get up and running with ChatGPT is by using a cheat sheet. Check out our [ChatGPT Cheat Sheet](/chatgpt-cheat-sheet).

    In ChatGPT prompt engineering, various elements play a critical role in shaping the user's prompt and obtaining the desired output. These elements are role, result, intent, context, and constraint.
  </>}
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/a76b8505-45d6-47f4-96e4-c173a6aa0b2b" />
**Figure: The content of `<introEmbed />` appears as the 'Show blurb' on the category page**

---

## asideEmbed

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
<asideEmbed
  variant="greybox"
  body={<>
    Hi Bob,

    Cleaning my inbox...
    Checked and this task was already done a few months ago
  </>}
  figureEmbed={{
    preset: "goodExample",
    figure: "Good example - Informing a task was already done",
    shouldDisplay: true
  }}
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/ee838617-e422-4732-8f47-b8a806ba117c" />

💡 *Tip:* Change `variant="greybox"` to `highlight`, `info`, etc. to change the box type.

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
  figureEmbed={{ preset: "default", figure: "Figure: Example caption", shouldDisplay: true }}
  src="/uploads/rules/rule/example.jpg"
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/96a361fc-ddf3-4245-b03e-50eac898f5e4" />


💡 **Tip:** When using an internal image, the path should follow this format: /uploads/rules/{rule-folder}/{image-name}

---

## figureEmbed

Use this to add a **caption or label** under an image or box.

**Caption styles:**
- `default` - normal caption  
- `badExample` - ❌ bad example  
- `okExample` - 😐 okay example  
- `goodExample` - ✅ good example  

**Example:**
```mdx
<figureEmbed figureEmbed={{
  preset: "goodExample",
  figure: "Figure: Good example - A GPT directory on the SSW intranet home page",
  shouldDisplay: true
}}/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/a2162554-62a0-4499-b622-a1349533a03b" />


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
  figureEmbed={{ preset: "goodExample", figure: "Good example - Nice email template", shouldDisplay: true }}
/>
```

**Screenshot**  
<img alt="image" src="https://github.com/user-attachments/assets/53bccffa-d744-433a-baa0-64ff47cf4e29" />
