Informações que juntamos até agora:

https://www.sublimetext.com/docs/3/api_reference.html

http://docs.sublimetext.info/en/latest/

Exemplo de plugin:

```python
import sublime
import sublime_plugin

class PromptGotoLineColumnCommand(sublime_plugin.WindowCommand):

    def run(self):
        self.window.show_input_panel("Goto Line Column:", "", self.on_done, None, None)
        pass

    def on_done(self, text):
        try:
            args = text.split(",")
            line = int(args[0])
            column = int(args[1])
            if self.window.active_view():
                self.window.active_view().run_command("goto_line_column", {"line": line, "column": column} )
        except ValueError:
            pass

class GotoLineColumnCommand(sublime_plugin.TextCommand):

    def run(self, edit, line, column):
        # Convert from 1 based to a 0 based
        line = int(line) - 1
        column = int(column) - 1

        # Negative line numbers count from the end of the buffer
        if line < 0:
            lines, _ = self.view.rowcol(self.view.size())
            line = lines + line + 1

        pt = self.view.text_point(line, column)

        self.view.sel().clear()
        self.view.sel().add(sublime.Region(pt))

        self.view.show(pt)
```