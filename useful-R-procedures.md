 given a vector of symptoms, and a vector of simultaneous symptoms separated by a control character, it creates a matrix where each simptom is a column, each row a simultaneous blabla, and each coefficient a logical var that is TRUE if symptom is in the simultaneous blabla and false otherwise


```
symptoms <- c("Anosmia", "Cough", "Fatigue", "Diarrhea", "Breath", "Fever")
names(symptoms) <- symptoms

subsets <- dat$combination

symptom_mat <- map_dfc(subsets, str_detect, symptoms) %>%
    data.frame() %>%
    t() %>%
    as_tibble()

colnames(symptom_mat)  <- symptoms

symptom_mat$count <- dat$count

symptom_mat %>% print(n = nrow(symptom_mat))
```