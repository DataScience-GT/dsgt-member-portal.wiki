Creates and inserts feedback details into db.
`export const createFeedback = async (f: Feedback)

Retrieves feedback from database (certain count).
`export const getFeedback = async (`
  `feedbackType: "bug" | "feature" | "change",`
  `count?: number`
`)