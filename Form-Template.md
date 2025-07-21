![Form template component](https://github.com/user-attachments/assets/520a2618-00e9-4615-b36a-154107e93f28)

This is the Form template. Its a template which uses the `Input` and `Button` component with a styled `div`. 
**Form Templates are good for**
 * ⏩ Quickly setting up a form without having to create forms over and over again
 * 📋 Handling Form data quick and easy

**However they have drawbacks such as**
 * ❌ Limited customizability: very limited to no customized features

Example usage can be found in the demo app but here is a quick snippet of a form:
```svelte
 <script lang="ts">
  import Button from "$lib/Button.svelte";
  import Card from "$lib/Card.svelte";
  import NavBar from "$lib/Card.svelte";
  import Input from "$lib/Input.svelte";
  import Form from "$lib/ui-template-components/Form.svelte";
  let name: string;
  let desc: string;
  function click(data: string) {
    console.log(`whatever ${data}`);
  }

  function updData(data: { input1: string; input2: string }) {
    name = data.input1;
    desc = data.input2;
  }
</script>

<Form
  type1="text"
  type2="text"
  placeholder1="Name"
  placeholder2="Description"
  submit="Sumbit"
  onSubmit={(data) => updData(data)}
  title="Example Form"
></Form>
```

_note: All components and template automatically `inherit` the font family used in the app. hence the font used in the screenshot can vary from different consumer apps_ 
         