# Create a workflow

1. Click the `Workflow` menu item at the top of galaxy
2. Click the button called `Create New Workflow`

	![Image of workflow menu](WorkflowMenu.png)

3. Enter a name and description for the new workflow and click `Create`
4. You should now have a blank workflow canvas.  Create an input box for the workflow by scrolling to the bottom left of the galaxy tool menu.  Under `Workflow Control` and then under `Inputs` you should see an `Input dataset` item. Click it to create a blank input box

	![Image add workflow input](MakeInputDataSet.png)

5. Now add workflow nodes for other tools by clicking on the relevant tool in the galaxy tool menu (left pane of galaxy). The tools to add are;
	- The `Select` tool from the `Find and Sort` submenu
	- The `Line/Word/Character` count tool from the `Text Manipulation` submenu

6. After adding these tools you can join them up by dragging from the outputs of one node to the inputs of the next

	![Image workflow join nodes](JoinWorkflowTools.png)

7. Save your workflow
	
	![Image save workflow](SaveWorkflow.png)

8. After saving the workflow return to the main `Workflow` menu (top of Galaxy) and select your new workflow to run it.  Before running the workflow you will be presented with a window that allows you to alter the workflow inputs. 

	![Image edit workflow inputs](EditWorkflowInputs.png)

	
