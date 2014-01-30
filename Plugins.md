This is a short description of the Imixs-Office-Workflow Plugins used typical in a model.

NOTE: The order of the plugin list should not be changed, because some plugins depend on other plugins.




1. **org.imixs.workflow.plugins.RulePlugin**
    * This Plugin can be used to compute the next activity by evaluating business rules 
2. **org.imixs.marty.plugins.ProfilePlugin**
    * The Plugin provides a mechanism to translate elements of an 
      activityEntity to replace placeholders for a user id with the corresponding
      user name. There for the plugin uses the profileService EJB
3. **org.imixs.marty.plugins.SequenceNumberPlugin**
    * This Plugin computes a sequence Number
4. org.imixs.marty.plugins.TeamPlugin
     * Computes the team members from the associated process and space entities.

5. org.imixs.marty.plugins.DeputyPlugin

6. org.imixs.workflow.plugins.AccessPlugin

7. org.imixs.marty.plugins.DMSPlugin

8. org.imixs.workflow.plugins.OwnerPlugin

9. org.imixs.workflow.plugins.jee.HistoryPlugin

10. org.imixs.workflow.plugins.LogPlugin

11. org.imixs.marty.plugins.ApplicationPlugin

12. org.imixs.workflow.plugins.ResultPlugin

13. org.imixs.marty.plugins.MailPlugin

14. org.imixs.workflow.plugins.jee.extended.LucenePlugin

