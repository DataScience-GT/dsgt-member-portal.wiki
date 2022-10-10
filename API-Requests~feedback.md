Creates and inserts feedback details into db.
`export const createFeedback = async (f: Feedback) => {`
  `await db("feedback").insert({`
    `user_id: f.user_id,`
    `satisfaction: f.satisfaction,`
    `action: f.action,`
    `urgency: f.urgency,`
    `content: f.content,`
  `});`
`};`

Retrieves feedback from database (certain count).
`export const getFeedback = async (`
  `feedbackType: "bug" | "feature" | "change",`
  `count?: number`
`) => {`
  `await db("feedback")`
    `.select(`
      `"feedback_id",`
      `"action",`
      `"urgency",`
      `"content",`
      `"resolved",`
      `"resolved_by",`
      `"created_at"`
    `)`
    `.whereNotNull("content")`
    `.andWhere("action", feedbackType)`
    `.orderBy("created_at", "desc")`
    `.orderBy("resolved", "asc")`
    `.limit(count || 500);`
`};`