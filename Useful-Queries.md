As you interact with the system there are a few things that you'll want to do - this page acts as a scratch pad for these queries.

## Mirror Selected Data Sources

If, for example, you have a few hundred IATI Activity sources selected on Production and are tracking down a bug and want to select the same sources you can run this query in the Developer Console in your browser (while navigated to the activity sources page on Production)

    $(":checked").parent().next().map(function(){
      return "$(\"td:contains('" + $(this).text() + "')\").prev().find(':checkbox').attr('checked', true)"
    }).get().join("\n")

This will produce a list of JavaScript statements that you can run when navigated to the activity sources page of your development box.  It will select all selected sources from production.  You can also deselect all sources first to get an exact copy of production sources,

    $(":checked").removeAttr('checked')