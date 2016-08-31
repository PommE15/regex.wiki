Welcome to the my regexp wiki!

To use escape characters in regex:

    function escapeRegexp(string) {
         // $& means the whole matched string
         return string.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
    }

To find * content wrapped in a pair of open and closer delimiter ex. tags, < * >, <! * ==>, *()*, ...
and remove the wrapper pair:

    let delimiter = {open: "*(", close: ")*"};
    let regexpWrapper = new RegExp(escapeRegexp(delimiter.open) + "(.*?)" + escapeRegexp(delimiter.close), "g"); 
    let stringWithoutWrapper = string.replace(regexpWrapper, (wrapperWithContent, content) => content.trim());