plt.figure(figsize=(8,5))
plt.scatter(df['attendance_percent'], df['total_score'])

plt.title('Attendance vs Total Score')
plt.xlabel('Attendance Percentage')
plt.ylabel('Total Score')

for i in range(len(df)):
    plt.annotate(
        df['student_id'][i],
        (df['attendance_percent'][i], df['total_score'][i])
    )

plt.show()


plt.figure(figsize=(8,5))
plt.hist(df['total_score'], bins=5)
plt.title('Distribution of Total Scores')
plt.xlabel('Total Score')
plt.ylabel('Number of Students')
plt.show()
